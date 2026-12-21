# Troubleshooting

Find the last successful step before changing options. An installation problem, a failed HTTP upgrade and a rejected WebSocket message can all appear to the application as a connection that never delivers useful data.

## The package installs but the first connection fails

1. Record the installed version with `pnpm list ventiws` in the application workspace.
2. Check the actual runtime platform, architecture and Linux libc. Compare them with the [binding matrix](https://github.com/farbenbuilds/ventiws/wiki/Native-Bindings-and-Architecture); macOS and Windows x64 have no libc selector.
3. Check that optional dependencies were installed and that the matching platform package is present in the deployed image. On Windows x64 the addon is bundled at `dist/ventiws-win32-x64.node` inside `ventiws`, so a broken or missing copy needs a reinstall. Reinstall inside the target environment when moving between systems.
4. If a checkout is being tested, run `pnpm build`. If a standalone example is being tested, confirm whether it resolves the published version or your checkout.

An unsupported target needs a supported deployment environment. Raising a message limit or changing the URL cannot repair a missing addon.

## The server listens but the client never opens

| Observation | First check | Next step |
| --- | --- | --- |
| Connection refused | Bound host and port | Read the actual bound address, especially for port zero. |
| TLS failure | Hostname and certificate chain | Test the same hostname through the same proxy path. |
| HTTP 200 | Endpoint routing | Check whether the proxy forwarded an upgrade or served a normal page. |
| HTTP 401 or 403 | Credentials and origin policy | Inspect the rejection without logging secrets. |
| HTTP 400 | Handshake syntax and extension negotiation | Try the smallest valid offer. Restore protocols and extensions separately. |
| An HTTP response but no final event | `unexpected-response` listener | Ensure the listener disposes of the response and finishes the attempt. |

For `noServer`, confirm exactly one component calls `handleUpgrade` for the request. Preserve the original head bytes. See [Handshake and Upgrade](https://github.com/farbenbuilds/ventiws/wiki/Handshake-and-Upgrade).

## A connection opens but messages fail

- **Text becomes binary.** Inspect `isBinary` and the outgoing send options. A Buffer can represent text in a message listener.
- **Only large messages fail.** Record decoded size and close code. Determine whether the public codec or the development engine received the message.
- **A message fails only when split.** Check `fin`, continuation ordering and fragment counts. Reproduce with the same byte sequence in one frame.
- **Memory rises during a broadcast.** Chart per-peer queue depth. Compare a slow reader with a fast reader, then disconnect the slow one and confirm its queue is released.
- **Compression appears inactive.** Inspect the negotiated extension and threshold before changing compressor settings.

## The process stays alive

Close the sender, accepted sockets and owned listener. Cancel reconnect and heartbeat timers. If a framework owns the HTTP server, release it through the framework. A test that spawns a child needs cleanup on success, early exit and startup timeout. The [Hono test harness](https://github.com/farbenbuilds/ventiws/blob/main/examples/hono-ventiws/test/harness.ts) demonstrates those paths.

## Prepare a useful report

Include package version, runtime, target and libc, server mode, a minimal message sequence, expected and observed events, error and close codes, and whether the case reproduces against `ws`. Keep credentials and private payloads out of public issues. Use the [security reporting process](https://github.com/farbenbuilds/ventiws/blob/main/SECURITY.md) for sensitive findings.
