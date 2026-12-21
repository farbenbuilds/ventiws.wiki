# Native bindings and architecture

This page describes the current package. A contributor checkout can build two native artifacts from the same source tree. Only one is required by a deployed application.

## Follow a received message

1. Node accepts a TCP or TLS connection and parses the HTTP request. The TypeScript compatibility layer decides how to upgrade it.
2. After upgrade, Node supplies byte chunks. The codec preserves parsing state across reads and validates WebSocket framing, masking and message limits.
3. Completed payloads cross the Node-API boundary. The TypeScript layer selects the requested binary representation and dispatches the public event.
4. A reply travels through send validation and encoding, then the Node transport writes the encoded bytes.

This division lets application code keep Node request objects, TLS settings and stream behavior. A defect before the HTTP response is usually best investigated in the client or server handshake. A malformed continuation frame belongs to the codec. A mismatch in callback shape belongs to event dispatch.

## Identify the artifact

| Artifact | Where it runs | What it exercises |
| --- | --- | --- |
| `ventiws.node` | Published platform binding and local builds | Tachyon-backed codec used by the public client and server; 371,256 bytes / 362.6 KiB (ReleaseSafe x86_64-linux) |
| `ventiws-engine.node` | Development checkout | Tachyon-backed native listener, connection handling, event queues and socket operations used by engine tests and benchmarks; 5,515,088 bytes / 5.26 MiB |

The release build excludes the development engine. A successful public import is insufficient evidence that the experimental listener works, and a native benchmark cannot establish the throughput of the public API.

## Choose the right limit

`engineLimits()` reads compiled capacities from the installed codec artifact. It exposes both engine capacities and codec ceilings. A ceiling is the largest configurable value. A default is what applies when you omit the option.

| Quantity | Current behavior |
| --- | --- |
| `maxPayload` | Public default 100 MiB. `maxPayloadBytes` gives the compiled ceiling. |
| `maxFragments` | Public default 16,384. The compiled ceiling is 65,537, which the Autobahn echo target opts into for the 4 MiB / 64-byte case. |
| `maxBufferedChunks` | Public default 262,144 retained reads. This counts chunks, not bytes. |
| `messageBytes` and `frameBytes` | Development engine storage sizes. The 64 KiB message bound applies to this route. |
| `inboundSlots` and `outboundSlots` | Counts of native queue entries. They are unrelated to the number of application subscribers. |

For `maxPayload` and `maxFragments`, zero selects the compiled ceiling. For `maxBufferedChunks`, zero disables that count check. A large message and thousands of tiny fragments stress different resources.

## Match the deployment target

| Runtime | Platform binding |
| --- | --- |
| Linux x64 glibc | `@ventiws/binding-linux-x64-gnu` |
| Linux x64 musl | `@ventiws/binding-linux-x64-musl` |
| Linux arm64 glibc | `@ventiws/binding-linux-arm64-gnu` |
| macOS Intel | `@ventiws/binding-darwin-x64` |
| macOS Apple silicon | `@ventiws/binding-darwin-arm64` |

Install dependencies for the target operating system, architecture and libc. Copying a host's native dependencies into an unrelated image can select the wrong binary. Windows and Linux arm64 musl are outside this release matrix.

The [transport decision](https://github.com/farbenbuilds/ventiws/blob/main/docs/adr/0001-transport-and-framing-ownership.md), [public addon decision](https://github.com/farbenbuilds/ventiws/blob/main/docs/adr/0003-codec-only-public-addon.md), [Tachyon migration decision](https://github.com/farbenbuilds/ventiws/blob/main/docs/adr/0004-tachyon-native-engine.md) and [platform definitions](https://github.com/farbenbuilds/ventiws/blob/main/src/builds/platforms.zig) explain the design.
