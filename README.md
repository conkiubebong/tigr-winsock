# tigr-winsock

Native IPv4 TCP sockets and ADB host-protocol transport for Tigr programs on Windows x64. Built on `ws2_32.dll` (Winsock2). All sockets are non-blocking; operations use explicit timeouts.

## Install

```
daomai install tigr-winsock
```

## Quick start

```tigr
from winsock import ws_connect, ws_send_text, ws_recv_exact, ws_close, ws_deadline, ws_init
import winsock

ws_init()
fd = ws_connect("93.184.216.34", 80, 3000)   # connect with 3-second timeout
if fd >= 0:
    dl = ws_deadline(5000)
    ws_send_text(fd, "GET / HTTP/1.0\r\nHost: example.com\r\n\r\n", dl)
    buf = bytearray(4096)
    n = ws_recv_exact(fd, buf, 0, 4096, dl)
    ws_close(fd)

# ADB transport
from winsock import adb_connect
fd = adb_connect(5037, 2000)
```

## API

### `ws_init() -> int`
Initialize Winsock 2.2 for the process (calls `WSAStartup` once). Returns 0 on success, `-code` on failure. Called automatically by socket-creating functions; calling it yourself is optional.

### `ws_connect(host: str, port: int, timeout_ms: int) -> int`
Connect to `host:port` with a timeout. Returns a socket fd >= 0, or `-code` on failure.

### `ws_listen(port: int) -> int`
Create a TCP listening socket on `0.0.0.0:port`. Returns the listening fd >= 0, or `-code`.

### `ws_listen_on(host: str, port: int, backlog: int) -> int`
Create a listening socket bound to a specific address.

### `ws_close(fd: int) -> int`
Close a socket. Returns 0 or `-code`.

### `ws_send_all(fd: int, buf: bytearray, off: int, n: int, deadline_ms: int) -> int`
Send exactly `n` bytes from `buf[off:]` before `deadline_ms`. Returns `n` or `-code`.

### `ws_recv_exact(fd: int, buf: bytearray, off: int, n: int, deadline_ms: int) -> int`
Receive exactly `n` bytes into `buf[off:]` before `deadline_ms`. Returns `n` or `-code`.

### `ws_send_some(fd: int, buf: bytearray, off: int, n: int) -> int`
One non-blocking send attempt. Returns bytes sent (>= 0) or `-code`.

### `ws_recv_some(fd: int, buf: bytearray, off: int, cap: int, timeout_ms: int) -> int`
One receive attempt with a relative timeout. Returns bytes received (>= 0) or `-code`.

### `ws_send_text(fd: int, text: str, deadline_ms: int) -> int`
Send a UTF-8 string. Returns the number of bytes sent or `-code`.

### `ws_now_ms() -> int`
Monotonic clock in milliseconds.

### `ws_deadline(timeout_ms: int) -> int`
Return an absolute deadline `timeout_ms` milliseconds from now. A negative timeout returns -1 (no deadline).

### `ws_err_name(r: int) -> str`
Return the short name of a result code: `"OK"` for `r >= 0`, else the WSA constant name.

### `WsPoller`
Poll multiple sockets for readiness (`WSAPoll`). `add(fd, token, interest)`, `set(fd, interest)`, `remove(fd)`, `poll(timeout_ms) -> list`.

### `adb_connect(port: int, timeout_ms: int) -> int`
Connect to the ADB server on `127.0.0.1:port` and set `TCP_NODELAY`. Returns a socket fd >= 0 or `-code`.

### Constants
`WS_WANT_READ`, `WS_WANT_WRITE` — interest flags for `WsPoller`.
`WS_E_EOF` — peer closed before the requested bytes arrived.
`WS_E_BADADDR` — unresolvable address text.
Common WSA error codes: `WSAETIMEDOUT`, `WSAECONNREFUSED`, `WSAECONNRESET`, and others.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ❌ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
