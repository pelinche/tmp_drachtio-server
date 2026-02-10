# Drachtio WebSocket Keepalive Fix — Long-Call Disconnection

## Problem Description

WebSocket connections are dropped during long calls (~10+ minutes), even though the SIP 
dialog is still active. The JSSIP client reports:

```
{
  code: 1001,
  error: true,
  reason: "Stream end encountered"
}
```

This is a **separate issue** from the handshake race condition documented in 
[WEBSOCKET-FIX.md](WEBSOCKET-FIX.md). That issue affects connections during the first few 
seconds after connect; this issue affects established, idle connections during active calls.

### Observed Behavior

- A call is established over WebSocket (WSS) using JSSIP/WebRTC.
- During the call, RTP media flows directly (peer-to-peer or via media server), while the 
  WebSocket carries only SIP signaling.
- After the initial INVITE/200/ACK exchange, the WebSocket becomes idle — no SIP messages 
  are sent for the duration of the call.
- After approximately 10+ minutes, the WebSocket connection is silently dropped.
- JSSIP fires `onclose` with code 1001.
- The SIP dialog is lost: BYE cannot be sent/received, call state becomes inconsistent.

### Why This Happens

During an active call, the WebSocket is idle from a SIP signaling perspective. The only 
mechanism keeping the underlying TCP connection alive are OS-level TCP keepalive probes:

```c
// Set in tport_ws_init_secondary()
SO_KEEPALIVE  = 1        // Enable TCP keepalive
TCP_KEEPIDLE  = 30s      // Start probing after 30s of idle
TCP_KEEPINTVL = 30s      // Probe interval
TCP_KEEPCNT   = 9        // (Linux default, not explicitly set)
```

TCP keepalive probes are empty ACK segments at the TCP layer. They are **insufficient on 
mobile networks** because:

1. **Carrier-Grade NAT (CGNAT)**: Many mobile carriers use CGNAT with aggressive NAT 
   binding timeouts (often 2-5 minutes). TCP keepalive probes are empty ACKs that some 
   CGNAT implementations do not count as "activity" — they only track data-carrying 
   segments. Once the NAT binding expires, the connection silently dies.

2. **Mobile OS power management**: iOS App Nap and Android Doze can delay or suppress TCP 
   keepalive probes when the app is backgrounded or the screen is off. The probes may not 
   be sent at the OS-configured interval.

3. **Cell tower handoffs**: During a cell handoff, TCP connections may experience brief 
   disruptions. If a keepalive probe is lost during this window, combined with the other 
   factors, the connection state may be lost.

### Why Drachtio Had No Application-Level Keepalive

Looking at the Sofia-SIP WebSocket transport vtables:

```c
// All 4 WS/WSS vtables have:
/* vtp_keepalive */ NULL,
```

And after the handshake completes:

```c
// In tport_ws_next_timer():
self->tp_params->tpp_keepalive = 0;   // Disarms the keepalive timer
```

This means that for the entire useful lifetime of a WebSocket connection (after the 
handshake completes), **there is zero keepalive mechanism** — no SIP CRLF pings, no 
WebSocket PING frames, nothing. The connection is entirely reliant on OS-level TCP 
keepalive probes.

---

## Root Cause

The Sofia-SIP WebSocket transport has no application-level keepalive for established 
connections. TCP keepalive probes are not reliable on mobile networks due to CGNAT, power 
management, and cell handoffs. An idle WebSocket connection during a long call silently 
dies because no data traverses the connection to refresh NAT bindings and prove liveness.

---

## Applied Fix

### Overview

Added periodic **WebSocket PING frames** (RFC 6455, opcode 0x9) to established WebSocket 
connections. These are proper WebSocket control frames that:

- Travel through the TLS layer correctly (unlike the raw CRLF pings that caused the 
  handshake bug)
- Are recognized by NAT devices as real data, refreshing NAT binding timers
- Are automatically responded to with PONG frames by compliant WebSocket clients
- Provide dead connection detection via PONG timeout

### Configuration Constants

```c
#define WS_PING_INTERVAL 30000   // Send PING every 30 seconds
#define WS_PONG_TIMEOUT  10000   // Close connection if no PONG within 10 seconds
```

These are defined at the top of `tport_type_ws.c`. The 30-second interval is chosen to 
stay well within typical CGNAT NAT binding timeouts (2-5 minutes) while avoiding excessive 
overhead.

### Changes

All changes are in `deps/sofia-sip/libsofia-sip-ua/tport/`:

#### 1. New struct fields (`tport_ws.h`)

```diff
 typedef struct tport_ws_s {
   tport_t  wstp_tp[1];
   wsh_t    ws;
   char     wstp_buffer[65536];
   size_t   wstp_buflen;
   SU_S8_T  ws_initialized;
   time_t connected;
+  su_time_t ws_last_ping;   /**< Time of last WS PING frame sent */
+  su_time_t ws_last_pong;   /**< Time of last WS PONG frame received */
   unsigned ws_secure:1;
   unsigned:0;
 } tport_ws_t;
```

And new function declaration:

```diff
 int tport_ws_ping(tport_t *self, su_time_t now);
 int tport_ws_pong(tport_t *self);
 int tport_ws_send_crlf_text_frame(tport_t *self);
+int tport_ws_ping_frame(tport_t *self, su_time_t now);
```

#### 2. PONG reception in `tport_recv_stream_ws()` (`tport_type_ws.c`)

PONG frames are now intercepted **before** the `N==0` end-of-stream check. This is 
critical because a PONG with an empty payload returns `N=0` from `ws_read_frame()`, which 
would otherwise be misinterpreted as end-of-stream and close the connection.

```diff
   N = ws_read_frame(&wstp->ws, &oc, &data);

   if (N == -2) {
       return 1;
   }

+  /* WebSocket PONG frame received — update timestamp for keepalive tracking.
+   * Must be checked before the N==0 end-of-stream test because a PONG with
+   * small payload can return a small N value.
+   */
+  if (N >= 0 && oc == WSOC_PONG) {
+    wstp->ws_last_pong = su_now();
+    return 1;
+  }

   if ((N == -1000) || (N == 0)) {
```

#### 3. Initialization of timestamps in `tport_ws_init_secondary()` (`tport_type_ws.c`)

```diff
   wstp->connected = time(NULL);
+  wstp->ws_last_ping.tv_sec = 0;
+  wstp->ws_last_ping.tv_usec = 0;
+  wstp->ws_last_pong.tv_sec = 0;
+  wstp->ws_last_pong.tv_usec = 0;
```

#### 4. New function `tport_ws_ping_frame()` (`tport_type_ws.c`)

Sends a proper WebSocket PING frame using `ws_write_frame()`, which goes through the TLS 
layer correctly:

```c
int tport_ws_ping_frame(tport_t *self, su_time_t now)
{
    tport_ws_t *wstp = (tport_ws_t *)self;
    ssize_t n;

    if (tport_has_queued(self))
        return 0;

    if (!wstp->ws_initialized || wstp->ws_initialized < 0)
        return 0;

    n = ws_write_frame(&wstp->ws, WSOC_PING, "", 0);

    if (n >= 0) {
        wstp->ws_last_ping = now;
    }

    return n >= 0 ? 0 : -1;
}
```

#### 5. Timer scheduling in `tport_ws_next_timer()` (`tport_type_ws.c`)

After the handshake completes (`ll >= 0`), the timer machinery now schedules:
- A PING send after `WS_PING_INTERVAL` since last PING
- A PONG timeout check after `WS_PONG_TIMEOUT` since last PING (if waiting for PONG)

```c
/* Schedule WebSocket PING keepalive for established connections */
if (ll >= 0 && WS_PING_INTERVAL > 0) {
    su_time_t ping_target;

    if (/* waiting for PONG */) {
        ping_target = su_time_add(wstp->ws_last_ping, WS_PONG_TIMEOUT);
        *return_target = ping_target;
        *return_why = "ws pong timeout";
    } else {
        ping_target = su_time_add(wstp->ws_last_ping, WS_PING_INTERVAL);
        *return_target = ping_target;
        *return_why = "ws ping keepalive";
    }
}
```

#### 6. Timer execution in `tport_ws_timer()` (`tport_type_ws.c`)

The timer callback now:
1. Checks for PONG timeout → closes connection with `EPIPE`
2. Sends PING if interval elapsed and not waiting for PONG

```c
/* WebSocket PING keepalive for established connections */
if (WS_PING_INTERVAL > 0 && wstp->ws_initialized > 0) {
    int waiting_for_pong = /* PING sent but no PONG yet */;

    /* PONG timeout → close dead connection */
    if (waiting_for_pong && /* timeout expired */) {
        tport_error_report(self, EPIPE, NULL);
        tport_close(self);
        goto done;
    }

    /* Send PING if interval elapsed */
    if (!waiting_for_pong && /* interval elapsed */) {
        tport_ws_ping_frame(self, now);
    }
}
```

---

## How It Works

```
Time 0s      : WSS connection established, handshake completes
Time 30s     : tport_ws_timer fires → sends WebSocket PING frame (opcode 0x9)
               Frame goes through TLS → proper encrypted WebSocket frame on wire
Time 30.01s  : Client's WebSocket layer receives PING → automatically replies PONG
Time 30.02s  : tport_recv_stream_ws receives PONG → updates ws_last_pong
Time 60s     : Next PING sent
...
Time Ns      : If PONG not received within 10s of PING → connection closed
```

### The PING/PONG lifecycle:

```
Drachtio (Sofia-SIP)                              JSSIP Client
    |                                                   |
    |-- WS PING frame (opcode 0x9) -->                 |
    |   (via ws_write_frame → TLS → TCP)               |
    |                                                   |
    |                  <-- WS PONG frame (opcode 0xA) --|
    |   (via ws_read_frame → TLS → TCP)                |
    |                                                   |
    | ws_last_pong = now                                |
    |                                                   |
```

### Dead connection detection:

```
Drachtio (Sofia-SIP)                              Mobile Client
    |                                                   |
    |-- WS PING frame -->              X (NAT died)     |
    |                                                   |
    | ... 10 seconds pass, no PONG ...                  |
    |                                                   |
    | tport_ws_timer: PONG timeout!                     |
    | → tport_error_report(EPIPE)                       |
    | → tport_close()                                   |
```

---

## Relationship to WEBSOCKET-FIX.md

| Aspect | WEBSOCKET-FIX.md | This fix |
|--------|-------------------|----------|
| **When** | First seconds after connect | 10+ minutes into a call |
| **Cause** | Raw CRLF bypassing TLS | No keepalive at all |
| **Phase** | During TLS/WS handshake | Established connection |
| **Load-dependent** | Yes (event loop congestion) | No (affects any idle WS) |
| **Fix** | Set `tpp_keepalive = 0` from start | Add WS PING frames |

Both fixes are in the same file (`tport_type_ws.c`) and are complementary. The first fix 
prevents a race condition during connection setup; this fix prevents idle connections from 
dying during long calls.

---

## Build Instructions

```bash
cd /path/to/drachtio-server
./bootstrap.sh
./configure
make
```

---

## Testing Checklist

1. **Short-lived connections**: Verify no regression — WebSocket connections for short 
   operations (REGISTER, single MESSAGE) work normally.

2. **Long calls (10+ minutes)**: Establish a call via WSS/JSSIP, let it sit for 15-30 
   minutes. The WebSocket should remain alive.

3. **PING/PONG in logs**: At `SU_DEBUG_7` level, verify "sent WebSocket PING frame" 
   messages appear every ~30 seconds on idle WSS connections.

4. **Dead connection detection**: Kill the client network (e.g., airplane mode) during a 
   call. The server should detect the dead connection within ~40 seconds (30s PING 
   interval + 10s PONG timeout) and clean up the transport.

5. **Mobile networks**: Test on actual mobile networks (4G/5G) with CGNAT. Verify long 
   calls survive for 30+ minutes — this is the primary scenario this fix addresses.

6. **Wireshark verification**: Capture traffic and verify that PING/PONG frames are 
   properly TLS-encrypted WebSocket frames (not raw bytes on the TCP socket).

---

## Tuning

The `WS_PING_INTERVAL` and `WS_PONG_TIMEOUT` constants are defined at the top of 
`tport_type_ws.c`:

```c
#define WS_PING_INTERVAL 30000   // 30 seconds — adjust if needed
#define WS_PONG_TIMEOUT  10000   // 10 seconds — adjust if needed
```

- **Decrease `WS_PING_INTERVAL`** if connections still die on aggressive CGNAT (e.g., try 
  15000 for 15 seconds).
- **Increase `WS_PING_INTERVAL`** if the ping traffic is too frequent for your scale.
- **Increase `WS_PONG_TIMEOUT`** if clients on very slow networks occasionally miss the 
  10-second window.

A future improvement could make these configurable via the Drachtio config file.
