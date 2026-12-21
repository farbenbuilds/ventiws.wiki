# Vanilla Node.js

Start here to see a round trip with ventiws on both ends. The [example](https://github.com/farbenbuilds/ventiws/blob/main/examples/vanilla-ventiws/index.ts) runs the server and client in one process. Nothing else needs to listen on your machine.

## Run the example

From a repository checkout with Node.js 22.18 or newer and pnpm, run

```sh
cd examples/vanilla-ventiws
pnpm install
pnpm typecheck
pnpm start
```

Look for `client received: echo: hello from Node`. The process closes both sockets and exits. To see just the application output, run `VENTIWS_LOG=0 pnpm start` in a POSIX shell.

## Follow one exchange

1. The server reads `PORT` from the environment. When omitted, port zero asks the operating system to choose a free port.
2. The client waits for the server's listening event and reads the assigned port through `address()`. This avoids racing the bind.
3. The client connects to the IPv4 loopback address. Its open handler sends a text greeting.
4. The server checks the binary flag. Text receives an echo prefix. Binary data goes back unchanged.
5. The client prints the reply and closes. Its close handler then closes the server.

## Adapt it

For a long-running service, separate client and server startup. The last step in this demo shuts down the entire listener when the single test client closes. In a shared service, make listener shutdown an explicit application decision. See the [Server Guide](https://github.com/farbenbuilds/ventiws/wiki/Server-Guide).

To compare two runtimes without changing the protocol, run the [Bun example](https://github.com/farbenbuilds/ventiws/wiki/Bun) next. To share a port with an HTTP application, continue to [Express sessions](https://github.com/farbenbuilds/ventiws/wiki/Express-Sessions) or [Hono](https://github.com/farbenbuilds/ventiws/wiki/Hono).
