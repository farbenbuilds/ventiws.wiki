# Express sessions

The [Express example](https://github.com/farbenbuilds/ventiws/blob/main/examples/express-session-ventiws/index.ts) uses the same session parser for HTTP routes and the WebSocket upgrade. It demonstrates how a browser's existing cookie can identify a connection before the application accepts it.

## Run the browser demo

Use Node.js 22.18 or newer and pnpm. From the repository root, run

```sh
cd examples/express-session-ventiws
pnpm install
pnpm typecheck
pnpm start
```

Open [localhost:8080](http://localhost:8080) in a fresh browser session. If the port is busy, set `PORT` before starting and use the selected port in the browser. Keep the same hostname for login and upgrade.

| Action | What to observe |
| --- | --- |
| Open WebSocket connection before login | The upgrade receives HTTP 401. The browser may display only a WebSocket error. |
| Simulate login | A POST to `/login` stores a generated user ID in the session. |
| Open WebSocket connection again | The browser sends the cookie with its upgrade request. The server responds with HTTP 101. |
| Send WebSocket message | Look at the server terminal for the message and user ID. The handler logs the message. |
| Simulate logout | A DELETE to `/logout` destroys the session and closes the tracked socket. |
| Try another connection | The server refuses the upgrade with HTTP 401 until the next login. |

Use the browser's Network panel to distinguish HTTP status codes from WebSocket close codes. A rejected upgrade has no established WebSocket session.

## Why the parser runs twice

Express middleware runs for ordinary HTTP requests. Node dispatches upgrade requests through the HTTP server's upgrade event. The example invokes the same parser there so the connection handler can read the user ID on the original request.

The WebSocket server uses `noServer: true`. After session validation, the HTTP listener passes the original request, socket and buffered head to `handleUpgrade`. The callback emits the connection event. The application disables built-in client tracking and stores its own user-to-socket map.

## Before adopting this pattern

The login button simulates identity by assigning a random identifier. Replace it with real authentication. Use a managed session secret and a suitable session store. Decide which origins may connect and how to handle expiration while a socket remains open.

The map stores one socket per user. A second tab can replace the first entry, and closing an older connection can remove the newer entry. For multiple tabs, track a set per identity, remove only the closing socket, and close all affected sockets on logout.

[Browser client](https://github.com/farbenbuilds/ventiws/blob/main/examples/express-session-ventiws/public/app.js) · [Handshake and Upgrade](https://github.com/farbenbuilds/ventiws/wiki/Handshake-and-Upgrade) · [Hono](https://github.com/farbenbuilds/ventiws/wiki/Hono)
