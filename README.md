# syshttp

[![BloodPkg](https://bloodpkg.org/badge/xxcreepz/blood-syshttp.svg)](https://bloodpkg.org/pkg/xxcreepz/blood-syshttp/)

HTTPS for [Blood](https://github.com/anomalyco/blood) through the operating system: the installed libcurl on macOS and Linux, WinHTTP on Windows.

Blood's own `pkg/tls` is unaudited and speaks TLS 1.3 only. Until that changes, this package lets a program use the system's TLS and its certificates. It is written in Blood alone, with no C sources, but it does use FFI.

- Requests never block the caller: `open`, then poll `read`. Made for programs with a window.
- Bytes arrive as the server sends them, so streamed answers work.
- `open` never follows redirects, so an API key stays with its server.
- `open_public` is for untrusted URLs. It checks the address actually connected to, so neither a redirect nor a DNS name can lead to a private network.

See `example/main.blood` for the whole setup: provide `syshttp.Live` and `PoolTasks` inside `std.Unsafe`, fork `Engine.run()`, and call `Engine.stop()` before joining it.

```
blood pkg add github:Xxcreepz/blood-syshttp@v0.1.0 --name syshttp
```

The package needs `allow_ffi: true` on its `Dep`.

Limits: GET and POST only, no cookies, 16 MiB unread per request (2 MiB for `open_public`). While it waits, the engine keeps one `PoolTasks` slot busy (on Windows, one per request), which can delay other tasks on machines with one or two cores. Intel Macs are untested. Not audited either: the TLS is the system's, the code around it is young.

MIT licensed.
