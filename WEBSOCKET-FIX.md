# Drachtio WebSocket Disconnection Issue — Analysis & Fix

## Problem Description

When using Drachtio as a WebRTC gateway with JSSIP clients, WebSocket connections are 
intermittently closed by the server shortly after the client connects. The mobile client 
reports:

```
{
  code: 1001,
  error: true,
  reason: "Stream end encountered"
}
```

This causes incoming calls to be lost because the SIP registration over WebSocket is 
dropped before the call can be handled.

### Observed Behavior

- A call arrives at Kamailio, which forwards it to Drachtio.
- The server app sends a push notification to wake the mobile.
- The mobile wakes up, connects via WSS, and sends a SIP REGISTER using JSSIP.
- Milliseconds later, Drachtio closes the WebSocket.
- The call is lost.

### Load Dependency

The issue is **not observed** (or extremely rare) on a server handling ~400 extensions, 
but is **frequent** on a server handling ~2,700 extensions. This is explained by the 
single-threaded event loop in Sofia-SIP becoming congested under load (see Root Cause below).

---

## Root Cause

The issue originates in the Sofia-SIP transport layer (Drachtio's fork: 
`davehorton/sofia-sip`), specifically in how WebSocket connections handle keepalive pings.

### The Race Condition

When a new WSS connection is accepted, `tport_ws_init_secondary()` in 
`libsofia-sip-ua/tport/tport_type_ws.c` sets:

```c
self->tp_params->tpp_keepalive = 5000;   // Arm a 5-second keepalive PING timer
self->tp_params->tpp_idle = UINT_MAX;    // Disable idle timeout (correct)
```

On the next timer cycle, `tport_ws_next_timer()` checks if the SSL/WebSocket handshake 
has completed. If it has, it disarms the keepalive:

```c
self->tp_params->tpp_keepalive = 0;      // Disarm the keepalive timer
```

**The race**: If the keepalive timer fires *before* `tport_ws_next_timer()` gets to 
disarm it (because the event loop is busy processing other connections), 
`tport_keepalive_timer()` executes and calls `tport_ws_ping()`.

### The Protocol Violation

`tport_ws_ping()` sends a raw SIP-level CR-LF-CR-LF ping (`\r\n\r\n`) directly on the 
TCP socket using `send()`:

```c
n = send(self->tp_socket, "\r\n\r\n", 4, 0);
```

This is a **SIP-over-TCP keepalive** mechanism (RFC 5626, Section 4.4.1). However, on a 
WSS (WebSocket Secure) connection, the TCP socket carries TLS-encrypted traffic. These 4 
unencrypted bytes are injected directly onto the wire, **bypassing the TLS layer entirely**.

The failure cascade is:

```
JSSIP        → sees: WebSocket closed unexpectedly → reports code 1001
  ↑
WebSocket API → sees: underlying connection lost
  ↑
TLS layer    → sees: invalid TLS record (0x0D is not a valid content type) → kills connection
  ↑
TCP socket   → receives raw \r\n\r\n bytes (unencrypted, outside TLS framing)
```

The client's TLS layer cannot parse these raw bytes as a valid TLS record. `0x0D` (CR) is 
not a recognized TLS content type, so it treats this as a **TLS protocol error** and tears 
down the connection. The browser's WebSocket API then fires `onclose`, and JSSIP reports 
error code 1001 with "Stream end encountered" — meaning the socket disappeared underneath 
it. JSSIP never sees the raw ping bytes; the corruption happens at the TLS layer.

Note: On plain WS (non-TLS) connections, the same raw bytes would instead corrupt the 
WebSocket framing layer, since the client expects properly framed WebSocket data.

### Why Load Matters

Sofia-SIP uses a **single-threaded event loop**. Under high load (2,700 extensions):

- SSL handshakes take longer (CPU-intensive, queued on one thread)
- Timer callbacks are delayed because the event loop is busy processing SIP traffic
- Mobile wake-ups cause **connection bursts** (multiple WSS handshakes at once)

This widens the race window, making it far more likely that the 5-second keepalive timer 
fires before the handshake completion callback can disarm it. At 400 extensions, the event 
loop has enough headroom that the race almost never triggers.

---

## Available Solutions

### Option A: Fix `tport_ws_ping()` to Use Proper WebSocket Frames

Change `tport_ws_ping()` to send a proper WebSocket PING frame (opcode 0x9) instead of 
raw CRLF bytes. The `ws_write_frame()` function is available for this purpose.

**Pros**: Preserves the SIP-level keepalive mechanism for WebSocket connections.  
**Cons**: Requires changes to the keepalive/pong logic to match WebSocket PONG frames 
(opcode 0xA) instead of raw CRLF. More invasive change.

### Option B: Disable SIP-Level Keepalive for WebSocket Connections (Recommended)

Set `tpp_keepalive = 0` from the start, so the raw CRLF ping mechanism never activates 
for WebSocket transports. TCP-level `SO_KEEPALIVE` (already configured at 30 seconds) 
handles liveness detection at the OS level. This is sufficient because:

- WebSocket connections are persistent and application-managed
- JSSIP and other WebSocket SIP clients handle their own keep-alive at the SIP level
- The OS TCP keepalive detects dead connections

**Pros**: Minimal change, eliminates the race condition entirely.  
**Cons**: No SIP-level keepalive from server to client (which is actually correct behavior 
for WebSocket — the client should manage this).

### Option C: Client-Side Workaround

Configure JSSIP to aggressively reconnect and re-register after disconnection. This does 
not fix the root cause — the call in progress is still lost.

**Not recommended** as a standalone solution.

---

## Historical Context: Why `tpp_keepalive = 5000` Existed

The `tpp_keepalive = 5000` was **not** part of the original WebSocket support. It was added 
by Dave Horton in commit `8573688d` (6 January 2022), as part of a larger commit titled:

> *"avoid calling SSL_shutdown when a registration over wss expires after the connection 
> was closed from the far end"*

That commit made several interrelated changes to `tport_type_ws.c`:

1. **Added `tpp_keepalive = 5000`** in `tport_ws_init_secondary()` — to arm the Sofia-SIP 
   timer machinery so that `tport_ws_next_timer()` would be called periodically.

2. **Added `tport_ws_next_timer()`** — a new function that uses the timer callback to 
   monitor the TLS/WebSocket handshake progress via `establish_logical_layer()`, enforce a 
   5-second handshake timeout, and set `tpp_keepalive = 0` once the handshake completed.

3. **Added `tport_set_secondary_timer(self)`** at the end of `tport_ws_init_secondary()` — 
   to kick-start the timer cycle.

4. **Added `tport_ws_timer()`** — closes connections where SSL was never established.

In other words, **the keepalive was repurposed as a handshake-monitoring timer**, not 
actually intended for keepalive pings. The 5-second value was chosen to match the handshake 
timeout window: the timer would fire periodically to check handshake progress, and once the 
handshake completed, it would be disarmed (`tpp_keepalive = 0`).

The unintended side effect — that the generic `tport_keepalive_timer()` would also fire 
and call `tport_ws_ping()`, sending raw CRLF bytes that bypass TLS — was never caught 
because it only manifests under load, when the timer fires before the handshake-complete 
callback gets to disarm it.

---

## Applied Fix (Option B)

Two changes in `deps/sofia-sip/libsofia-sip-ua/tport/tport_type_ws.c`:

### Change 1: Disable Raw Keepalive in `tport_ws_init_secondary()`

```diff
   self->tp_has_connection = 1;
-  self->tp_params->tpp_keepalive = 5000;
+  self->tp_params->tpp_keepalive = 0;
 
   /* override the default 30 minute timeout on tport connections */
   self->tp_params->tpp_idle = UINT_MAX;
```

**Why**: Setting `tpp_keepalive` to 0 prevents the raw CRLF ping from ever being sent on 
WebSocket connections. The race condition is eliminated because there is no timer to race 
against.

### Change 2: Explicit Handshake Re-Check Timer in `tport_ws_next_timer()`

```diff
   } else if (ll < 0) {
       time_t now = time(NULL);
       if (now - wstp->connected > 5) {
           punt = 2;
+      } else {
+          /* Handshake still in progress - schedule re-check in 100ms */
+          su_time_t ntime = su_time_add(su_now(), 100);
+          if (su_time_cmp(ntime, *return_target) < 0)
+              *return_target = ntime, *return_why = "ws handshake";
       }
   } else {
       self->tp_params->tpp_keepalive = 0;
   }
```

**Why**: The original code relied on the `tpp_keepalive` timer to periodically re-invoke 
`tport_ws_next_timer()` so it could check the handshake progress and enforce the 5-second 
handshake timeout. With `tpp_keepalive` set to 0, no timer would fire, meaning stalled 
handshakes would never be detected and cleaned up.

This change explicitly schedules a 100ms re-check timer while the handshake is in progress, 
maintaining the 5-second timeout for stalled SSL/WebSocket handshakes without depending on 
the keepalive mechanism.

---

## What Remains Unchanged

- **TCP-level SO_KEEPALIVE**: Still active at 30-second intervals (set in 
  `tport_ws_init_secondary()`). Detects dead TCP connections at the OS level.
- **TCP_KEEPIDLE / TCP_KEEPINTVL**: Still set to 30 seconds.
- **TPTAG_PONG2PING(1)**: Still set in `controller.cpp` for non-WebSocket transports 
  (TCP/TLS). Only WebSocket transports are affected by this fix.
- **Idle timeout**: Still UINT_MAX for WebSocket (connections are never closed due to 
  inactivity by the server).
- **SSL handshake timeout**: Still 5 seconds. Stalled handshakes are still cleaned up.

---

## Build Instructions

After applying the fix, rebuild drachtio-server normally. Sofia-SIP is compiled as part of 
the drachtio build process:

```bash
./bootstrap.sh
./configure
make
```

---

## Testing Checklist

1. **WebSocket connections should not drop after REGISTER** — connect a JSSIP client and 
   verify the connection remains stable.
2. **Stalled SSL handshakes should still be cleaned up** — simulate a connection that 
   never completes the handshake; verify it is closed after ~5 seconds.
3. **SIP-over-TCP keepalive should still work** — verify that CRLF ping/pong still 
   functions on plain TCP and TLS transports (unaffected by this change).
4. **Load test with 2,700+ WebSocket connections** — verify no spurious disconnections 
   under production-equivalent load.
