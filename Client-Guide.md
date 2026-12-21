# Client guide

A client starts with an HTTP request. Until the peer agrees to upgrade, failures usually involve DNS, TCP, TLS, the requested path or HTTP policy. After `open`, investigate WebSocket framing and the application protocol.

## Set up an attempt

1. Supply the endpoint using `ws:` or `wss:`. Keep path and query parameters intact. For TLS, make the certificate and hostname match the destination.
2. Supply subprotocols only if the service expects them. Treat the list as offers. Check the selected `protocol` after opening.
3. Attach `error`, `close` and `message` listeners immediately. Wait for `open` before calling `send`.
4. Record the negotiated `extensions`, elapsed connection time and selected protocol. Avoid logging authorization headers or query credentials.

The constructor supports `WebSocket(address, options)` and `WebSocket(address, protocols, options)`. The client uses protocol version 13 by default. A connection attempt needs its own timeout budget. The closing handshake has a separate `closeTimeout`.

## Observe the HTTP result

| Signal | Meaning | Application responsibility |
| --- | --- | --- |
| `upgrade` | The peer sent an upgrade response | Inspect response headers. Wait for `open` before sending. |
| `unexpected-response` | The endpoint answered with ordinary HTTP | A registered listener takes responsibility for the response. Consume or dispose of it and finish the attempt. |
| `error` before `open` | Connection setup failed | Capture the cause, destination and phase. Check proxy and certificate configuration. |
| `close` after `open` | The established connection ended | Release subscriptions and decide whether a new connection is appropriate. |

Without an `unexpected-response` listener, the client aborts the request and reports an error. An observing listener changes that behavior. Read [the response handler](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/client/unexpected.ts) before adding one purely for metrics.

## Redirects and reconnects

Redirect following defaults to off. When enabled, the default maximum is ten hops. A `wss:` to `ws:` redirect is refused. Fix a misconfigured redirect at the origin instead of weakening the original URL.

For reconnects, keep one owner for scheduled attempts. Both `error` and `close` can occur for the same attempt. Clear the prior timer, stop retries after deliberate shutdown, and restore only subscriptions that are still valid. A local write callback cannot tell you which messages the remote application processed.

[Handshake and Upgrade](https://github.com/farbenbuilds/ventiws/wiki/Handshake-and-Upgrade) · [Close and Errors](https://github.com/farbenbuilds/ventiws/wiki/Close-and-Errors)
