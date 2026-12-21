# Backpressure

A connection can accept messages faster than the network or the remote application can consume them. There are three different quantities to track: bytes in your application queue, bytes waiting to leave the local socket and messages awaiting an application acknowledgement.

## Choose the right signal

| Signal | What it tells you | What remains unknown |
| --- | --- | --- |
| `socket.bufferedAmount` | Locally queued outgoing bytes | Whether the peer processed any message |
| `send` callback | Completion or error for that local send | Remote application acceptance |
| Duplex `write` returns false | Stop writing until the stream drains | The size of queues elsewhere in the pipeline |
| `pause()` and `resume()` | Control inbound delivery | Whether outbound capacity is available |

On the public Node transport, the queue calculation uses the transport's pending writes. The development engine also tracks native staging. See [the calculation](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/socket/payload.ts).

## Bound a producer

Choose a byte budget per peer and a total budget for the process. Check the next message's size before enqueueing it. When a peer reaches the high watermark, pause that producer or apply a defined overflow policy. Resume only after the queue drops below a lower watermark. The gap avoids repeated stop/start cycles.

A state feed can replace an outdated snapshot with a newer one. An ordered transaction feed may need durable replay or an explicit disconnect. Make that decision at the application layer. Silently dropping an ordered record makes later records ambiguous.

## Work through a slow broadcast

Suppose 500 clients each have a 256 KiB application queue. At capacity, those queues alone can retain 125 MiB before counting socket buffers, payload metadata and compression state. Sharing immutable messages can reduce duplicate allocations, but a slow recipient can still keep an old payload alive.

Track per-peer queued bytes, time above the watermark, dropped or replaced messages and disconnect reasons. Run one slow consumer beside a fast one. A healthy result keeps the fast client's latency stable, reaches the chosen slow-client policy and releases retained work when the slow client closes.

## Avoid false fixes

Increasing `maxPayload` changes the allowed size of an incoming message. It cannot accelerate a slow outbound link. Pausing incoming reads can help an overloaded consumer, but an independent timer or publisher may continue sending. Bound that producer too.

[Messages and Streams](https://github.com/farbenbuilds/ventiws/wiki/Messages-and-Streams) · [Performance](https://github.com/farbenbuilds/ventiws/wiki/Performance)
