# tigr-winsock

Native IPv4 TCP sockets and ADB host protocol transport for Windows x64.

## Capabilities

Install with `daomai install tigr-winsock`. Imports: `winsock`, `ws_sock`, `adb_transport`. Depends on `tigr-bytesutil` and `tigr-adb`. Uses Windows Winsock. Verified targets: Windows x64 native. See the [consumer example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Connect or listen on nonblocking TCP sockets and transfer bytes before deadlines | `ws_connect`, `ws_listen`, `ws_accept`, `ws_send_all`, `ws_recv_exact` | `winsock/tcp/ws_sock.tg` |
| Wait on several sockets with Winsock polling | `WsPoller` | `winsock/tcp/ws_sock.tg` |
| Send framed requests and read ADB host command replies | `adb_connect`, `adb_host_query`, `adb_request`, `AdbReply` | `winsock/adb/adb_transport.tg` |

The socket wrapper supports IPv4 TCP and single-threaded polling. Its ADB helpers connect to a local host service.

## Install

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-adb-0.1.6
daomai install tigr-winsock
```

## Source layout

The main package is `winsock`. Use `from winsock import WsPoller` for the package entry point. The implementation is grouped under `winsock/tcp/`, `winsock/adb/`. The ZIP preserves existing import names through the compatibility entries `ws_sock.tg` and `adb_transport.tg` at the repository root. For a source checkout, put the repo root in the search paths.

## Import

Save this as `app.tg`, run `daomai build app.tg -o app.exe` and execute `app.exe`.

```tigr
from ws_sock import ws_cleanup, ws_close, ws_listen, ws_local_port

listener = ws_listen(0)
if listener >= 0:
    print(ws_local_port(listener) > 0)
    ws_close(listener)
    ws_cleanup()
```

The example opens a loopback listener on an available port, prints `True` and releases Winsock resources. `ws_sock` manages sockets and polling. `adb_transport` handles framing and replies from a local ADB service. Native compilation is required for the Windows DLL calls.

## API (`ws_sock.tg`)

A socket is an `int` (the Winsock `SOCKET`). Every socket the module creates is non-blocking.

| Function | Result |
| --- | --- |
| `ws_init() -> int` | `WSAStartup(2.2)` once; 0 or -code. Called implicitly by every socket-creating function |
| `ws_cleanup() -> None` | `WSACleanup` |
| `ws_now_ms() -> int` | monotonic ms (`time.monotonic`) |
| `ws_deadline(timeout_ms) -> int` | absolute deadline; -1 for a negative timeout (none) |
| `ws_remaining(deadline_ms) -> int` | ms left (0 when passed, -1 for none) |
| `ws_connect(host: str, port, timeout_ms) -> int` | connected socket or -code (`-WSAECONNREFUSED`, `-WSAETIMEDOUT`, ...) |
| `ws_listen(port) -> int` | listening socket on 127.0.0.1 (port 0 = ephemeral), backlog 128 |
| `ws_listen_on(host, port, backlog) -> int` | same, any IPv4 interface |
| `ws_local_port(fd) -> int` | bound port (`getsockname`) |
| `ws_accept(lfd, timeout_ms) -> int` | accepted socket, or `-WSAETIMEDOUT` |
| `ws_send_some(fd, buf, off, n) -> int` | one non-blocking send; bytes taken, 0 = would block |
| `ws_recv_some(fd, buf, off, cap, timeout_ms) -> int` | > 0 bytes, 0 = peer closed (FIN), `-WSAETIMEDOUT`, -code |
| `ws_send_all(fd, buf, off, n, deadline_ms) -> int` | n or -code |
| `ws_recv_exact(fd, buf, off, n, deadline_ms) -> int` | n, `-WS_E_EOF`, `-WSAETIMEDOUT`, -code |
| `ws_last_count() -> int` | bytes moved by the last `send_all`/`recv_exact`, also after a failure |
| `ws_send_text(fd, text, deadline_ms) -> int` | `send_all` of the UTF-8 bytes of a `str` |
| `ws_wait(fd, events, timeout_ms) -> int` | `WSAPoll` on one socket: revents, 0 = timeout, -code |
| `ws_set_nonblocking(fd, on) / ws_set_nodelay(fd, on) -> int` | 0 or -code |
| `ws_get_nodelay(fd) / ws_so_error(fd) -> int` | option value or -code |
| `ws_shutdown(fd, how) -> int` | `WS_SHUT_RD`/`WS_SHUT_WR`/`WS_SHUT_BOTH` |
| `ws_close(fd) -> int` | `closesocket` |
| `ws_resolve_ipv4(host) -> int` | IPv4 literal, `"localhost"`, else `getaddrinfo` (AF_INET); address as int or -code |
| `ws_parse_ipv4(text)`, `ws_ipv4_text(addr)`, `ws_sockaddr_in(addr, port)` | pure helpers |
| `ws_err_name(r) -> str`, `ws_error(r) -> WsError`, `ws_is_timeout(r) -> bool` | error naming |

`buf` is a `bytearray` (`list[u8]`); `off`/`n` (or `cap`) must lie inside it, otherwise the call
returns `-WSAEFAULT` without touching the socket. `timeout_ms` is relative (0 = one attempt, < 0 =
forever); `deadline_ms` is absolute on `ws_now_ms()` (< 0 = none), so one deadline can bound a
whole exchange of many reads and writes.

### Poller

```tigr
p: WsPoller = WsPoller()
p.add(fd, WS_WANT_READ | WS_WANT_WRITE)    # add or change; p.set is the same; p.remove(fd)
n: int = p.wait(timeout_ms)                # sockets with events, 0 on timeout, -code
for fd in p.readable: ...                  # data, a pending accept, EOF or a reset
for fd in p.writable: ...
for fd in p.errored: ...                   # POLLERR / POLLHUP / POLLNVAL
```

Sockets registered with flags 0 stay registered but are skipped. A socket with `POLLHUP`/`POLLERR`
and read interest is also listed in `readable`, so the reader's `recv` reports the EOF/error.
One `WSAPoll` call per `wait`; registration is a linear list (fine for tens of sockets).

## Error model

Every function returns an `int`; `r >= 0` is success, `r < 0` is an error with code `-r`:
a WSA error number (`WSAECONNREFUSED` 10061, `WSAETIMEDOUT` 10060, `WSAECONNRESET` 10054, ...)
or a code of this library (`WS_E_EOF` 1: closed before `n` bytes; `WS_E_BADADDR` 2;
`ADB_E_PROTOCOL` 3; `ADB_E_FAIL` 4). `ws_err_name(r)` gives the short name (`"WSAECONNREFUSED"`,
`"EOF"`, `"OK"`); `ws_error(r)` gives a `WsError(code, name)` value. Network failures never
raise or trap; the caller checks the result. Timeouts are always `-WSAETIMEDOUT`, including a
zero-timeout attempt that found nothing. `ws_recv_some` returning 0 is the orderly close.

## Structure layouts (x64, filled by hand in `bytearray`)

| Structure | Size | Fields (offset) |
| --- | --- | --- |
| `WSADATA` | 408 (512 allocated) | `wVersion` u16 @0, `wHighVersion` u16 @2, `iMaxSockets` u16 @4, `iMaxUdpDg` u16 @6, `lpVendorInfo` ptr @8, `szDescription[257]` @16, `szSystemStatus[129]` @273 |
| `sockaddr_in` | 16 | `sin_family` u16 LE @0 (=2), `sin_port` u16 **BE** @2, `sin_addr` 4 bytes network order @4, `sin_zero[8]` @8 |
| `WSAPOLLFD` | 16 | `fd` SOCKET u64 @0, `events` i16 @8, `revents` i16 @10, pad @12 |
| `fd_set` | 520 | `fd_count` u32 @0, pad @4, `SOCKET fd_array[64]` @8 |
| `timeval` | 8 | `tv_sec` i32, `tv_usec` i32 (a `list[i32]` of 2) |
| `ADDRINFOA` | 48 | `ai_flags` i32 @0, `ai_family` @4, `ai_socktype` @8, `ai_protocol` @12, `ai_addrlen` size_t @16, `ai_canonname` @24, `ai_addr` @32, `ai_next` @40 |
| `MIB_TCPTABLE` | 4 + 20 n | `dwNumEntries` @0; rows from @4: `dwState` @0, `dwLocalAddr` @4 (network order), `dwLocalPort` @8 (network order, low 16 bits), `dwRemoteAddr` @12, `dwRemotePort` @16 |

Signatures follow winsock2.h: `SOCKET` is `int` (64-bit), C `int`/`long` are `i32`, `u_long`/
`ULONG`/`DWORD` `u32`, `WORD` `u16`. `FIONBIO` (0x8004667E) is passed as the 32 bits of the
`long` through a `u32` parameter. `connect` waits with `select` (a failed non-blocking connect is
reported in `exceptfds`, then `SO_ERROR`); everything else waits with `WSAPoll`.

## adb transport (`adb_transport.tg`)

| Function | Result |
| --- | --- |
| `adb_connect(port, timeout_ms) -> int` | socket to 127.0.0.1:port with `TCP_NODELAY` |
| `adb_host_query(fd, cmd, deadline_ms) -> AdbReply` | request, status, `<hex4><text>` (host:version, host:devices-l) |
| `adb_request(fd, cmd, deadline_ms) -> AdbReply` | request whose OKAY has no payload (`host:transport-id:<id>`, a service); FAIL message read |
| `adb_send_request`, `adb_read_status`, `adb_read_hex4_text`, `adb_read_ascii` | Send a framed request, read its status, decode a length-prefixed payload or read a fixed-length text payload |
| `adb_count_lines(text) -> int` | devices in a `host:devices[-l]` payload |
| `adb_tcp_listening(port) -> int` | 1/0 from the system TCP listener table (`GetExtendedTcpTable`); opens no socket |
| `adb_err_name(r) -> str` | `ws_err_name` plus the two ADB codes |

`AdbReply`: `rc` (< 0 transport error), `okay` (OKAY vs FAIL), `text` (payload or FAIL message).
Framing uses `hostproto.host_request_frame`, `is_okay_status`, `is_fail_status`, `hex4_len_of`;
the version is decoded with `adb_version_of`. No tigr-adb change was needed.

`tests/adb_live_check.tg` sends only `host:version` and `host:devices-l`, each on its own connection, and
only after `adb_tcp_listening(5037)` shows a listener; otherwise it prints `SKIP` and exits 0. It
prints the server version and the device count, never serial numbers.

## Limits

- Windows x64 only; IPv4 only (no IPv6, `getaddrinfo` asked for AF_INET); TCP only (no UDP);
  no TLS; no `SO_REUSEADDR`/keep-alive/buffer-size options exposed (add `setsockopt` wrappers the
  same way as `ws_set_nodelay`).
- Single-threaded: the poller is the concurrency model. Nothing here is safe to call from a
  thread C created.
- A refused connect on Windows takes about 2 s even on loopback (the stack retries after RST);
  measured 2023-2028 ms here. Deadlines below that end the attempt with `-WSAETIMEDOUT`.
- `WsPoller` scans linearly and rebuilds the `WSAPOLLFD` array on each `wait` (O(n) per call).
- `ws_connect` limits the wait loop to one socket (`select` with one entry per set).
- Byte buffers are `list[u8]`; `tigr-viewphone-core`'s demultiplexers use `list[int]` (0..255), so
  feeding them needs a copy loop or a `list[u8]` variant of their readers.

## Verification

```sh
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1 -Daomai daomai.exe -BytesutilDir <tigr-bytesutil> -AdbDir <tigr-adb>
```

Loopback socket tests (70 + 7 + 11 checks: basics, 50 connections, a 6 MiB echo) and the in-process ADB fixture (21 checks), all on ports the system picks. Native Windows x64 builds only.

## Version 0.2.0: what changed

* `ws_send_some` and `ws_recv_some` no longer allocate. 0.1.x made a fresh `bytearray(n)` (zero filled, `n` = the caller's capacity, often 64 KiB) on every call and the compiler packed it again for the FFI call. Now one process-wide native block (`WS_IO_CHUNK` = 64 KiB) is passed to `send`/`recv` by address and only the bytes moved are copied. A call moves at most `WS_IO_CHUNK` bytes (a short count was always legal for these two functions; `ws_send_all` and `ws_recv_exact` loop).
* Measured on DaoMai 0.2.4, Windows x64, loopback: 32 MiB through `ws_send_some`/`ws_recv_some` 829 ms (40 MB/s) before, 206 ms (162 MB/s) after; 20,000 small reads offered a 64 KiB buffer 14,130 ms before, 239 ms after (`tests/bench_io.tg`).
* **Breaking changes: none.** Every exported name, signature and result code is unchanged (`WS_IO_CHUNK` is new).
* This module stays Windows only on purpose, because existing consumers (`DaoMaiViewPhone-Tigr`) use its Winsock-level names (`ws_*`, `WSA*`, the raw externs). New code, and anything that must run on Linux, should use `tigr-net` (`tigr_net`: IPv4/IPv6, TCP and UDP, one API on Windows and Linux, address types, a poller). Migration is not required.
See [MODULE_MAP.md](MODULE_MAP.md) for dependencies.
