# Server guide

The most important server decision is who accepts the HTTP request. Choose exactly one of `port`, `server` or `noServer: true`. Combining modes makes ownership ambiguous and fails option validation.

| Mode | Listener owner | Appropriate use |
| --- | --- | --- |
| `port` | ventiws | A dedicated WebSocket endpoint |
| `server` | Your application | An existing HTTP or HTTPS server with a WebSocket route |
| `noServer: true` | Your router | Multiple endpoints, framework adapters or authorization before upgrade |

## Dedicated port

Wait for `listening` before advertising the address. A port of zero lets the operating system select a free port, which is useful for tests. Read `address()` after binding. Before the listener starts, there may be no address to report.

Install a server `error` listener for bind and listener failures. In each `connection` callback, install socket-level `error`, `message` and `close` handlers. A connection error belongs to one peer and requires its own handling.

## Existing listener

With `server`, start the HTTP listener yourself. Use `path` when one endpoint should handle a specific pathname. For several independent WebSocket services sharing one HTTP listener, use a single router with `noServer` instances and dispatch each upgrade once. Calling `address()` on a `noServer` instance raises `ERR_INVALID_STATE` because it owns no listener.

See [Handshake and Upgrade](https://github.com/farbenbuilds/ventiws/wiki/Handshake-and-Upgrade) for ownership of the request, transport and buffered head.

## Tracking and fan-out

Client tracking defaults to enabled. The server's `clients` set represents connections it tracks. Keep application membership, authorization and subscriptions separately. When broadcasting, check each recipient's `readyState` and apply a per-client queue policy. One congested connection should not determine delivery for every peer.

## Shutdown order

1. Stop admitting upgrades. An externally managed server may still be serving ordinary HTTP requests.
2. Stop producers and ask open clients to close. A service going away commonly uses code 1001.
3. Start server shutdown and track the close callback. A tracked connection can delay completion.
4. Apply your shutdown deadline. Terminate peers that cannot drain and release timers and subscriptions.
5. Close the external HTTP listener only if your component owns it.

[Server lifecycle source](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/server/close.ts) · [Backpressure](https://github.com/farbenbuilds/ventiws/wiki/Backpressure) · [Hono](https://github.com/farbenbuilds/ventiws/wiki/Hono)
