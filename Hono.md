# Hono walkthrough

The [standalone example](https://github.com/farbenbuilds/ventiws/tree/main/examples/hono-ventiws)
serves a WebSocket route at `/ws` and echoes text and binary messages.

## What it does

The example uses these package versions.

- `hono` `^5.0.3`
- `@hono/node-server` `^2.1.13`
- `ventiws` `latest` (resolved to `1.0.0-rc.9` during verification)
- `typescript` `^7.1.2`, `@types/node` `^26.6.12`
- Node.js `>=22.18.0`

`examples/hono-ventiws/index.ts`:

```ts
import { serve, upgradeWebSocket } from "@hono/node-server";
import { Hono } from "hono";
import { WebSocketServer } from "ventiws";
import { echoMessage } from "./echo.ts";

const app = new Hono();

app.get(
  "/ws",
  upgradeWebSocket(() => ({
    onMessage: echoMessage,
  })),
);

/// `noServer` hands the upgrade to Hono via @hono/node-server's `serve` hook.
const wss = new WebSocketServer({ noServer: true });

const port = Number(process.env.PORT ?? 0);

serve({ fetch: app.fetch, port, websocket: { server: wss } }, (info) => {
  console.log(`listening on http://localhost:${info.port}`);
});
```

`examples/hono-ventiws/echo.ts` forwards the message payload directly:

```ts
export function echoMessage(event: EchoMessageEvent, ws: EchoSocket): void {
  // SAFETY: @hono/node-server emits only string for text and ArrayBuffer for binary frames.
  ws.send(event.data as string | ArrayBuffer);
}
```

`serve` receives `fetch: app.fetch` and `websocket: { server: wss }`, where `wss`
is a ventiws `WebSocketServer` created with `noServer: true`. Hono's
`upgradeWebSocket` handles `/ws`, and `onMessage` echoes text and binary frames.

## Run

Clone the repository and enter the example directory.

```sh
git clone https://github.com/farbenbuilds/ventiws.git
cd ventiws/examples/hono-ventiws
pnpm install
pnpm start
```

`pnpm start` runs `node index.ts`. With no `PORT`, the OS picks a free port and
the process prints the bound URL. Set `PORT=8080` to pin one.

## Verify

```sh
pnpm typecheck
pnpm test
```

`pnpm test` runs `node --test test/*.smoke.ts`. The smoke suite covers text and
binary echo frames (checking bytes and the binary flag with a bounded exchange
timeout), a failed-spawn rejection, a stalled-startup timeout that kills the
child before rejecting, and the `echoMessage` helper pass-through for a Node
Buffer. Socket tests shut the server down after each test. The `.smoke.ts`
suffix keeps the standalone example out of the repository's root Vitest
discovery.

The five smoke checks and typecheck passed with `ventiws@1.0.0-rc.9`.
The example tracks `latest`, so a fresh install may resolve a newer release.
