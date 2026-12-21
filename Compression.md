# Compression

WebSocket compression begins during the HTTP upgrade. A client offers `permessage-deflate`, the server decides whether to accept it, and each eligible message can then be compressed. The three stages are independent.

## Defaults and negotiation

The public client offers compression by default. The public server defaults to disabled. Enable `perMessageDeflate` on the server for a negotiated exchange. After `open`, inspect `extensions` on both ends before drawing conclusions from message sizes.

The rc.6 codec uses one-shot compression. It negotiates independent compression contexts for the two directions. A message does not rely on a dictionary retained from the preceding message. Repeated small records may therefore compress less effectively than they would with a shared history.

| Peer requirement | What to expect |
| --- | --- |
| Server compression window below 15 bits | The implementation cannot promise a smaller server window. Check negotiation failure or rejection before investigating payloads. |
| Legal smaller client window | A server can accept that client offer. The client and server window parameters constrain different directions. |
| Outbound fragmented message | The send path skips compression across the fragments. |
| Inbound fragmented compressed message | The receive path supports decoding and reassembly. |

## Identify why a message stayed uncompressed

1. Was the extension negotiated? Check the response and `socket.extensions`.
2. Did the send request disable compression? A per-message decision can override eligibility.
3. Is the message complete in one send? Check `fin` and whether a prior fragmented message is open.
4. Is the payload at least the configured threshold? The default is 1,024 bytes. Count encoded bytes, not JavaScript characters.

Test sizes just below, at and above the threshold. Keep framing and payload contents constant while changing the setting. Small random binary messages often cost CPU without yielding meaningful size savings.

## Measure before enabling globally

Compare CPU time, latency, throughput and bytes transferred with compression off and on. Test representative text and already-compressed media separately. Retain a decoded message limit. Wire size alone does not bound the memory required after inflation.

[Negotiation](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/extensions/deflate.ts) · [Send eligibility](https://github.com/farbenbuilds/ventiws/blob/main/src/compat/socket/codec-send.ts) · [Migration details](https://github.com/farbenbuilds/ventiws/blob/main/docs/migrating.md)
