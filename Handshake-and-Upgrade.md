# Handshake and upgrade

An HTTP upgrade transfers an existing connection into a WebSocket session. Node supplies a request, the underlying socket and a `head` buffer. The buffer contains bytes already read after the HTTP headers. A fast client can send its first frame in the same packet.

## Route an upgrade exactly once

1. Select a route from the request pathname. Keep regular HTTP routes on the HTTP server.
2. Decide which component owns rejection. Check origin, credentials and application access before accepting a protected route.
3. Forward the original `request`, `socket` and `head` to `handleUpgrade` on the selected `noServer` instance. Replacing a nonempty head with an empty buffer loses data.
4. Use the accepted WebSocket in the completion callback. If the application uses server-level `connection` listeners, dispatch the accepted connection once through that path.
5. Leave all subsequent frame reads and writes to the WebSocket connection. Remove temporary HTTP handlers that would also consume bytes.

The [Hono adapter](https://github.com/farbenbuilds/ventiws/wiki/Hono) already owns this routing step. Adding another upgrade listener for the same route can cause double handling.

## Where decisions belong

| Hook | Use it for | Common mistake |
| --- | --- | --- |
| `shouldHandle(request)` | Check whether the path belongs to this server | Treating a path match as authentication |
| `verifyClient` | Decide whether to accept an offered connection | Leaving an asynchronous check unfinished |
| `handleProtocols` | Choose one offered application protocol | Returning arbitrary text or an unoffered value |
| `headers` | Inspect or extend the outgoing response headers | Copying untrusted request strings into the response |
| `wsClientError` | Handle an invalid opening request | Registering a handler without closing or responding to the socket |

Subprotocols identify the application conversation. Extensions change wire behavior. A selected protocol such as an application version and an extension such as `permessage-deflate` can coexist.

## Diagnose a failed upgrade

An HTTP 200 often means the ordinary request handler answered. A 401 or 403 points to a policy decision. For a 400, inspect the method, path, upgrade headers, version, key, protocol list and extension offer. If the server sent 101 but the first message fails, check for duplicate upgrade handlers and lost `head` bytes.

For an integration test, send an upgrade and the first masked frame together. Assert one accepted connection and one complete first message. Repeat with a rejected pathname and assert zero connections.

[Server upgrade source](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/server/upgrade.ts) · [Server Guide](https://github.com/farbenbuilds/ventiws/wiki/Server-Guide)
