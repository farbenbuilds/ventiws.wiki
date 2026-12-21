# Testing and Autobahn

Pick the test layer that can observe the behavior you changed. A unit test can prove a frame length is rejected before a buffer is allocated. A public client test can establish which error and close events an application receives. These answer different questions.

## Choose a check

| Question | Command in a development shell |
| --- | --- |
| Does the Zig logic work independently of Node? | `zig build test` |
| Can Node load and call both local artifacts? | `pnpm build:binding` followed by the relevant suites under `tests/binding` |
| Does the complete TypeScript suite pass? | `pnpm test` rebuilds the bindings and runs Vitest once |
| Does the public behavior agree with the pinned ws peer? | `pnpm test:compat` after building the bindings |
| Do source, test and consumer types agree? | `pnpm typecheck` and `pnpm build`. The build ends with declaration checks. |
| Is the Hono integration runnable? | In `examples/hono-ventiws` run `pnpm install`, `pnpm typecheck` and `pnpm test` |

The standalone Hono checks use Node's test runner. Their `.smoke.ts` suffix keeps them separate from root Vitest discovery. Run both layers when changing the example.

## Design a useful regression

Reduce the behavior to a single observable difference. For a fragmented UTF-8 bug, split one multibyte character across reads and assert the delivered message. Add a malformed sequence and assert its error and close code. Check that the test fails for the intended reason before changing implementation. Finish with the focused test and then the broader suites.

## Reproduce a fragment policy failure

The public server defaults to 16,384 fragments per message. A 4 MiB message split into 64-byte frames needs 65,536 data frames. A sender can also finish with an empty continuation. If the server closes with 1008, check the number of fragments as well as the payload length. Increasing the payload allowance alone leaves the fragment policy in force.

The [public echo target on main](https://github.com/farbenbuilds/ventiws/blob/main/tests/autobahn/echo-server.mjs) opts into 65,537 fragments. The default stays 16,384 and the compiled ceiling is 65,537. Setting `maxFragments: 0` selects the compiled ceiling. The target runs the built public package with `perMessageDeflate: true` and the default 100 MiB `maxPayload`.

The [PR #83 action run](https://github.com/farbenbuilds/ventiws/actions/runs/50773204526) splits the suite across four matrix jobs: 301 core cases, 90 in group 12, 54 in groups 13.1 through 13.3 and 72 in groups 13.4 through 13.7. A missing report or a container exit with zero cases leaves coverage incomplete. The action passes `PYPY_GC_NURSERY=4MB` to the testsuite container: PyPy sizes its GC nursery from CPU cache, and large-cache 8 GiB runners otherwise exhaust memory and SIGKILL the container (exit 137) in the compression groups.

## Read a conformance report

Autobahn sends protocol cases to a WebSocket endpoint. Always identify the endpoint, payload bound, case selection and recorded commit before comparing runs. The action workflow runs four independent jobs against the public target and fails when an evaluated case is classified failed.

| Category | Count | Interpretation |
| --- | ---: | --- |
| Selected | 517 | Cases across the four matrix jobs |
| Passed | 505 | Strict pass under the action classifier |
| Non-strict | 9 | Core cases accepted by `fail-on: failed`: 3.2, 3.3, 4.1.3, 4.1.4, 4.2.3, 4.2.4, 5.15, 6.4.2 and 6.4.4 |
| Informational | 3 | Core cases reported without a pass or fail verdict |
| Failed | 0 | No failed cases |

The matrix jobs all reported `Result: passed` under policy `failed`. Group 12, group 13-1 and group 13-2 were strict pass throughout. Inspect individual case behavior and closure results in the uploaded per-job artifacts before counting a protocol regression.

For the current workflow, see the [test guide](https://github.com/farbenbuilds/ventiws/blob/main/tests/README.md), [workflow](https://github.com/farbenbuilds/ventiws/blob/main/.github/workflows/autobahn.yml) and [compliance notes](https://github.com/farbenbuilds/ventiws/blob/main/docs/compliance.md).
