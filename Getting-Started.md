# Getting started

The shortest way to verify an installation is a complete exchange. A successful import alone can miss binding failures because parts of the native surface load lazily.

## Check your environment

For the standalone Node examples, use Node.js 22.18 or newer and pnpm. These examples execute TypeScript directly. Applications that bundle or transpile their own source have a separate build step.

The published package selects a native binding for Linux x64 with glibc or musl, Linux arm64 with glibc, macOS x64 or arm64, or Windows x64. The Windows x64 addon is bundled inside the main `ventiws` package rather than installed as a separate `@ventiws/binding-*` package. Check the runtime where the application will actually run. A macOS laptop, a Windows host and an Alpine container need different artifacts.

## Run the loopback example

1. Clone [ventiws](https://github.com/farbenbuilds/ventiws) or open an existing checkout.
2. Enter [examples/vanilla-ventiws](https://github.com/farbenbuilds/ventiws/blob/main/examples/vanilla-ventiws). Run `pnpm install` in that directory. Each Node example has its own workspace.
3. Run `pnpm start`. The server binds a local port. A client connects, sends a text message, receives the reply and closes.
4. Look for `client received: echo: hello from Node`. The process should exit by itself. The port and timing vary.

If there is a listening record but no reply, identify whether the client reached `open`. If it did, look at the server's message handler. If it did not, inspect the URL and the HTTP upgrade. [Troubleshooting](https://github.com/farbenbuilds/ventiws/wiki/Troubleshooting) covers both paths.

## Bring it into your application

Run `pnpm add ventiws` in the application package. Use `WebSocketServer` to accept connections, `WebSocket` to initiate one, and `createWebSocketStream` when an existing component consumes a Node stream. The default export is the client constructor. The logger has its own `ventiws/logging` entry point.

Decide who owns the port before creating the server. A dedicated service can listen directly. If a framework already owns the port, route the upgrade through it. See the [Server Guide](https://github.com/farbenbuilds/ventiws/wiki/Server-Guide).

## Know what you tested

The standalone example resolves the published package through `latest`. Editing source in the parent checkout does not change that dependency. To test a library change, build the checkout and run its suites as described in [Contributing](https://github.com/farbenbuilds/ventiws/wiki/Contributing). Record the version resolved by `pnpm list ventiws` alongside any bug report.
