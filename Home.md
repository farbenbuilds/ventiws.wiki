# ventiws developer guide

ventiws connects a Node.js WebSocket application to a native Zig frame codec. It exposes a familiar `ws` API. Node owns the network connection, so existing HTTP routing, TLS configuration, request objects and upgrade listeners still matter.

**Version covered: 1.0.0-rc.10.** The examples follow the main branch. The package is a release candidate. A development build also includes an experimental native server. Its limits and test results describe a different path from the one installed by application users.

## Choose a starting point

| Your task | Start here | What you will learn |
| --- | --- | --- |
| Run the first connection | [Getting Started](https://github.com/farbenbuilds/ventiws/wiki/Getting-Started) | Install the platform binding, run a loopback exchange and verify shutdown |
| Move an existing service | [Migrating from ws](https://github.com/farbenbuilds/ventiws/wiki/Migrating-from-ws) | Compare options, redirects, errors and compression against your existing service |
| Accept connections | [Server Guide](https://github.com/farbenbuilds/ventiws/wiki/Server-Guide) | Decide who owns the listener, track clients and drain them |
| Connect to a service | [Client Guide](https://github.com/farbenbuilds/ventiws/wiki/Client-Guide) | Choose protocols and distinguish a failed upgrade from a dropped connection |
| Integrate an HTTP router | [Handshake and Upgrade](https://github.com/farbenbuilds/ventiws/wiki/Handshake-and-Upgrade) · [Hono](https://github.com/farbenbuilds/ventiws/wiki/Hono) | Route one request to one handler and preserve bytes already read |
| Process traffic | [Messages and Streams](https://github.com/farbenbuilds/ventiws/wiki/Messages-and-Streams) · [Backpressure](https://github.com/farbenbuilds/ventiws/wiki/Backpressure) | Preserve frame type and keep slow consumers bounded |
| Tune the wire format | [Compression](https://github.com/farbenbuilds/ventiws/wiki/Compression) | Understand negotiation, thresholds and fragmentation |
| Investigate a failure | [Close and Errors](https://github.com/farbenbuilds/ventiws/wiki/Close-and-Errors) · [Logging](https://github.com/farbenbuilds/ventiws/wiki/Logging) · [Troubleshooting](https://github.com/farbenbuilds/ventiws/wiki/Troubleshooting) | Identify the layer that failed and gather reproducible evidence |

## Run an example

- [Node.js echo client and server](https://github.com/farbenbuilds/ventiws/wiki/Vanilla-Node)
- [Bun client with a ventiws server](https://github.com/farbenbuilds/ventiws/wiki/Bun)
- [Effect RPC and streaming](https://github.com/farbenbuilds/ventiws/wiki/Effect-RPC)
- [Express sessions and authenticated upgrades](https://github.com/farbenbuilds/ventiws/wiki/Express-Sessions)
- [Hono routing](https://github.com/farbenbuilds/ventiws/wiki/Hono)

## Work on the library

Read [Native Bindings and Architecture](https://github.com/farbenbuilds/ventiws/wiki/Native-Bindings-and-Architecture) before changing the boundary between Node and Zig. [Testing and Autobahn](https://github.com/farbenbuilds/ventiws/wiki/Testing-and-Autobahn) explains which checks exercise each route. [Performance](https://github.com/farbenbuilds/ventiws/wiki/Performance) covers measurement and comparison. [Contributing](https://github.com/farbenbuilds/ventiws/wiki/Contributing) takes a change through review and wiki maintenance.

For an individual signature, open the [public declarations](https://github.com/farbenbuilds/ventiws/blob/main/src/types/ws.d.ts). Cross-check behavioral details in the [compatibility matrix](https://github.com/farbenbuilds/ventiws/blob/main/COMPATIBILITY.md) and [changelog](https://github.com/farbenbuilds/ventiws/blob/main/CHANGELOG.md).
