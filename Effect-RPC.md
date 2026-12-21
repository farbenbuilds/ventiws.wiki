# Effect RPC

Use this example when a WebSocket carries typed operations and streams. The transport accepts connections through ventiws. Effect owns the RPC protocol, schemas, handlers and resource scopes. The client uses Node's global WebSocket implementation.

## Run a unary call and a stream

Use Node.js 22.18 or newer and pnpm. From the repository root, run

```sh
cd examples/effect-rpc-ventiws
pnpm install
pnpm typecheck
pnpm start
```

Look for two application messages among the lifecycle records.

```text
client received: echo: hello from the client
client received: 3 ticks
```

The process should exit after the second reply. The server chooses a free port and accepts the RPC endpoint at `/rpc`.

## Read the example in this order

1. [rpc.ts](https://github.com/farbenbuilds/ventiws/blob/main/examples/effect-rpc-ventiws/rpc.ts) defines the shared group. Echo takes a string field named `message` and returns an object with a prefixed message. Tick takes a numeric `count`. Its streaming handler emits objects with values starting at zero.
2. [server.ts](https://github.com/farbenbuilds/ventiws/blob/main/examples/effect-rpc-ventiws/server.ts) exposes the ventiws listener as an Effect SocketServer. Each accepted connection becomes an Effect socket. The protocol layer uses newline-delimited JSON, and scoped finalizers close resources.
3. [client.ts](https://github.com/farbenbuilds/ventiws/blob/main/examples/effect-rpc-ventiws/client.ts) builds the typed client, invokes Echo, then collects Tick with count three. It logs the collection length, so you see one line for the stream.
4. [index.ts](https://github.com/farbenbuilds/ventiws/blob/main/examples/effect-rpc-ventiws/index.ts) waits for the port, initializes the managed runtime, runs the client against that address and disposes of the runtime.

## Extend the contract

Start with the payload and success schemas. Register the operation in the shared group, provide its handler and exercise it through the typed client. Keep serialization consistent on both sides. A generic text echo client can complete the WebSocket handshake without speaking the RPC protocol.

The demo collects a finite stream. For a long-lived stream, consume items incrementally, bound any input that controls allocation and define how cancellation releases the connection. A count of three is convenient for a test. An unchecked count from another process can cause the handler to construct an oversized array.

## Diagnose a stalled call

Check the endpoint path first. Then check that the runtime started the protocol layer before the client connected. If Echo succeeds but Tick never completes, check stream completion and the client's collection step. If the process stays alive after both replies, inspect runtime disposal and connection finalizers.

[Backpressure](https://github.com/farbenbuilds/ventiws/wiki/Backpressure) · [Messages and Streams](https://github.com/farbenbuilds/ventiws/wiki/Messages-and-Streams)
