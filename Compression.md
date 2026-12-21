# Compression

WebSocket compression begins during the HTTP upgrade. A client offers `permessage-deflate`, the server decides whether to accept it, and each eligible message can then be compressed. The three stages are independent.

## Which native implementation runs?

The current package loads the codec addon, which uses Tachyon's native RFC 7692 codec (`src/engine/codec/{deflate,inflate}.zig`) over Zig's standard DEFLATE implementation. Node handles the HTTP upgrade and the socket; the addon handles compression and decompression. The development engine addon uses the same Tachyon codec through `src/engine/server/compression.zig`.

To check what users receive, build the codec-only addon and exercise the public client and server against an independent peer such as `ws`. Check the negotiated parameters, decoded bytes and close behavior for messages over the configured limit.

## Defaults and negotiation

The public client offers compression by default. The public server defaults to disabled. Enable `perMessageDeflate` on the server for a negotiated exchange. After `open`, inspect `extensions` on both ends before drawing conclusions from message sizes.

The codec declines context takeover in both directions: every message starts from an independent compression context, so a message does not depend on a dictionary retained from the preceding message. Both `server_no_context_takeover` and `client_no_context_takeover` are written and required. Repeated small records may therefore compress less effectively than they would with shared history.

| Peer requirement | What to expect |
| --- | --- |
| Server compression window 8..15 bits | Every legal RFC 7692 window is supported and echoed. Tachyon emits stored blocks for 8..14 and uses Zig's standard compressor at 15. |
| Legal client window | A server accepts any legal client offer; an offered numeric `client_max_window_bits` is echoed when the server sets no override, matching `ws`. The client and server window parameters constrain different directions. |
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
