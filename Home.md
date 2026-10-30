# Documentation

Viltrum 1.x is a small HTTP/1.1 framework for [V](https://vlang.io) on a zero-allocation core: one
`SO_REUSEPORT` epoll worker per CPU, a compile-time JSON encoder, Linux only. HTTPS runs in-process on the same
workers, or TLS terminates at a reverse proxy (Caddy, nginx).

## Start here

| Doc | When to read |
|-----|----------------|
| [Getting Started](Getting-Started) | Install, first server |
| [Request and Response](Request-and-Response) | `Ctx` request and response calls, middleware |
| [Connections](Connections) | Workers, buffers, limits, timeouts |
| [Static Files](Static-Files) | Static files: directories, `c.file`, caching validators, ranges |
| [Forms and Uploads](Forms-and-Uploads) | Urlencoded forms, multipart uploads, upload limits |
| [TLS](TLS) | HTTPS listeners, certificate reload, TLS policy |
| [HTTP 2](HTTP-2) | HTTP/2 cleartext (h2c) beside HTTP/1.1, what handlers see, limits |
| [WebSocket](WebSocket) | WebSocket routes, callbacks, closing, limits |
| [Streaming and SSE](Streaming-and-SSE) | Streaming responses and Server-Sent Events: timers, sends from any thread, generated bodies |
| [Deploy](Deploy) | Caddy/nginx, Host, timeouts, supervisor |
| [Releasing](Releasing) | Semantic-release and commit conventions |

Also: [../CHANGELOG.md](https://github.com/Tuntii/viltrum/blob/main/CHANGELOG.md), [../benches/RESULTS.md](https://github.com/Tuntii/viltrum/blob/main/benches/RESULTS.md), examples in
[../examples/README.md](https://github.com/Tuntii/viltrum/blob/main/examples/README.md) (`hello`, `rest`, `features`, `https`, `ws_chat`).

## Not on the 1.x core yet

Generic upgrade and hijack, the HTTP client, non-Linux platforms. They return on the new core.

## v0.13 reference (not 1.x)

[Upgrade v0.13](Upgrade-v0.13) describes the v0.13 upgrade API and is kept for reference only.
