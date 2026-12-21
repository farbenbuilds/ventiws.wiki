# Messages and streams

A transport read, a WebSocket frame and an application message have different boundaries. One read can contain multiple frames. A single message can span frames and reads. Choose an API based on which boundary the application needs.

## Preserve message type

The EventEmitter `message` listener receives `data` and `isBinary`. A text message can arrive as a Buffer. Use the flag to choose decoding. Treating every Buffer as binary changes text echoes into binary messages. Converting every payload to a string corrupts arbitrary bytes.

For a transparent relay, preserve the flag when sending. A good test sends text that contains multibyte characters followed by binary bytes containing zero and 255. Verify both the received type and the byte sequence.

## Select binary delivery

| `binaryType` | Result | Useful when |
| --- | --- | --- |
| `nodebuffer` | Node Buffer | Interacting with Node libraries |
| `arraybuffer` | ArrayBuffer | Passing data to typed-array consumers |
| `fragments` | A collection of message pieces | The receiver can consume a list of buffers |
| `blob` | Blob where supported by the runtime | Integrating with Blob-oriented APIs |

The fragments setting changes the representation of a delivered binary message. It does not turn the message callback into one callback per TCP read. Check the [payload conversion code](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/socket/payload-binary.ts) if preserving fragment boundaries matters.

## Send a fragmented message

Start with `fin: false`, continue with further pieces, and finish with `fin: true`. Keep only one fragmented message in progress per socket. Once a message has started, the following pieces belong to that message. Do not interleave another producer's data. Fragmented sends also change [compression eligibility](https://github.com/farbenbuilds/ventiws/wiki/Compression).

## Use a Node Duplex

`createWebSocketStream(socket, options)` maps received messages to readable chunks and writes to sends. A byte-stream consumer may combine or split chunks. Keep explicit application framing if downstream parsing depends on record boundaries.

The adapter pauses reads when pushing into the readable side signals pressure. It resumes them when the stream requests more data. On the writable side, respect the return value of `write`. Finish with `end` for an orderly close. Destroying the stream can terminate the underlying socket.

[Stream implementation](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/stream.ts) · [Backpressure](https://github.com/farbenbuilds/ventiws/wiki/Backpressure)
