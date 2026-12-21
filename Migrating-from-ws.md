# Migrating from ws

Start with a route you can replay locally. Use the same server options, message fixtures and peers for both implementations. Keep the existing `ws` version available in your test environment until the comparison is complete.

## Inventory the boundary

| Existing dependency | What to check |
| --- | --- |
| Default or named client import | Both select `WebSocket`. Confirm your bundler loads the native package on the target platform. |
| `WebSocketServer` attached to HTTP | Keep the same HTTP listener and path. Preserve any authorization and protocol selection logic. |
| `createWebSocketStream` | Verify text conversion, pressure handling, end and destroy behavior with your actual consumer. |
| Subclasses or private properties | Identify which internals are being used. ventiws returns explicit socket records and does not promise compatibility with private `ws` fields. |
| Log collection | Decide whether lifecycle output belongs on stdout. Set `VENTIWS_LOG=0` before import if it would corrupt machine-readable output. |

## Exercise one change at a time

1. Capture the original sequence of events for a successful connection and a rejected request. Include the negotiated protocol and extensions.
2. Switch only the server. Keep a `ws` client and compare text, a binary payload containing zero bytes, ping/pong and an orderly close.
3. Switch only the client against the original server. Repeat with a redirect and an HTTP rejection.
4. Run the same exchange with both sides using ventiws. Add a slow receiver and an oversized message. Compare error codes, close codes and resource use.

## Differences that affect application logic

- A secure `wss:` client refuses a redirect to `ws:`. Correct the redirect target at the server or proxy.
- A socket accepted by the server has an empty `url` string. Read the request URL from the connection callback when routing.
- A negative or nonnumeric `closeTimeout` is rejected during construction. Validate configuration before starting listeners.
- Some errors share a code with `ws` while using different wording. Compare `error.code` and the close event independently.
- Compression uses independent messages. Review [Compression](https://github.com/farbenbuilds/ventiws/wiki/Compression) if a peer insists on context takeover; every legal 8..15-bit compression window is supported.

The [migration notes](https://github.com/farbenbuilds/ventiws/blob/main/docs/migrating.md) and [compatibility matrix](https://github.com/farbenbuilds/ventiws/blob/main/COMPATIBILITY.md) cover more edge cases. Retain a rollback path until the actual deployment image has loaded its binding and completed the exchange.
