# Documentation

Viltrum 2.x is a small HTTP framework (HTTP/1.1, HTTP/2, HTTP/3, WebSocket) for [V](https://vlang.io) on a zero-allocation core: one
`SO_REUSEPORT` epoll worker per CPU, a compile-time JSON encoder, Linux only. HTTPS runs in-process on the same
workers, or TLS terminates at a reverse proxy (Caddy, nginx).

Questions the docs do not answer: ask on [Discord](https://discord.gg/NbMmHHUAyM).

## Start here

| Doc | When to read |
|-----|----------------|
| [Getting Started](Getting-Started) | Install, first server |
| [Request and Response](Request-and-Response) | `Ctx` request and response calls, middleware |
| [Connections](Connections) | Workers, buffers, limits, timeouts |
| [Static Files](Static-Files) | Static files: directories, `c.file`, caching validators, ranges |
| [Templates](Templates) | HTML pages from Mustache templates (`c.render`), escaped by default |
| [Forms and Uploads](Forms-and-Uploads) | Urlencoded forms, multipart uploads, upload limits |
| [TLS](TLS) | HTTPS listeners, certificate reload, TLS policy |
| [HTTP/2](HTTP-2) | HTTP/2 cleartext (h2c) beside HTTP/1.1, what handlers see, limits |
| [HTTP/3](HTTP-3) | HTTP/3 over QUIC on a TLS listener's port, what it does not serve yet, limits |
| [gRPC](gRPC) | gRPC unary calls over HTTP/2: routes, trailers, what is not served |
| [WebSocket](WebSocket) | WebSocket routes, callbacks, closing, limits |
| [Streaming and SSE](Streaming-and-SSE) | Streaming responses and Server-Sent Events: timers, sends from any thread, generated bodies |
| [HTTP Client](HTTP-Client) | Calling other HTTP services from a handler (`c.fetch`): upstreams, pooling, errors, timeouts |
| [Deploy](Deploy) | Caddy/nginx, Host, timeouts, supervisor |
| [Upgrading](Upgrading) | Moving from 1.x to 2.0 |
| [Releasing](Releasing) | Semantic-release and commit conventions |

Also: [../CHANGELOG.md](https://github.com/Tuntii/viltrum/blob/main/CHANGELOG.md), [../benches/RESULTS.md](https://github.com/Tuntii/viltrum/blob/main/benches/RESULTS.md), examples in
[../examples/README.md](https://github.com/Tuntii/viltrum/blob/main/examples/README.md) (`hello`, `rest`, `features`, `https`, `ws_chat`, `sse`).

## Not in 2.x yet

Generic upgrade and hijack, `https://` upstreams for the HTTP client, non-Linux platforms.

## v0.13 reference (not 1.x or 2.x)

[Upgrade v0.13](Upgrade-v0.13) describes the v0.13 upgrade API and is kept for reference only.
