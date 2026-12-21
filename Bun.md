# Bun

The [Bun example](https://github.com/farbenbuilds/ventiws/blob/main/examples/bun-ventiws/index.ts) pairs a ventiws server with Bun's built-in WebSocket client. It is a useful check that a client from a different implementation can connect and exchange a message.

## Run it

From the repository root with Bun installed, run

```sh
cd examples/bun-ventiws
bun install
bun run typecheck
bun run start
```

Expect `client received: echo: hello from Bun`, then the process should exit. The example uses the published package and executes TypeScript directly.

## Compare it with Node

| Step | Bun example | Vanilla Node example |
| --- | --- | --- |
| Read a fixed port | `Bun.env.PORT` | `process.env.PORT` |
| Server constructor | ventiws | ventiws |
| Client constructor | Bun global | ventiws |
| Receive text | DOM-style `onmessage` reads `event.data` | EventEmitter listener reads the payload argument |
| Finish | Client close handler stops the server | Client close handler stops the server |

Both examples wait for the selected port before dialing. The greeting exercises text delivery. It does not establish that your application's binary conversion, compression or reconnect policy works.

## Diagnose a difference

If both examples fail before listening, check the [platform binding](https://github.com/farbenbuilds/ventiws/wiki/Native-Bindings-and-Architecture). If only the Bun client fails after opening, compare the event object with the argument shape expected by your callback. A DOM event wraps its payload. Passing the whole event into a decoder changes the value being decoded.

See [Messages and Streams](https://github.com/farbenbuilds/ventiws/wiki/Messages-and-Streams) for binary representations and the [Node guide](https://github.com/farbenbuilds/ventiws/wiki/Vanilla-Node) for the other client implementation.
