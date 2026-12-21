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

The [public echo target in PR #83](https://github.com/farbenbuilds/ventiws/blob/2e90b2dbd57fad3aa3e028bea4d0516d8b7fdc14/tests/autobahn/echo-server.mjs) opts into 65,537 fragments. That branch keeps the default and raises the compiled ceiling. Setting `maxFragments: 0` selects the compiled ceiling. A release built with the older 16,384 ceiling cannot opt into a higher count.

The [action run](https://github.com/farbenbuilds/ventiws/actions/runs/50764031515) splits the suite across four reports. Check the individual totals against 301 core cases, 90 in group 12, 54 in groups 13.1 through 13.3 and 72 in groups 13.4 through 13.7. A missing report or a container exit with zero cases leaves coverage incomplete.

## Read a conformance report

Autobahn sends protocol cases to a WebSocket endpoint. Always identify the endpoint, payload bound, case selection and recorded commit before comparing runs. In this repository the historical development endpoint has a 65,536-byte limit. Certain large cases exercise that limit before the suite can evaluate the intended behavior.

[Run 50722029389](https://github.com/farbenbuilds/ventiws/actions/runs/50722029389) tested the **draft action migration** on the development route. These numbers describe that run only.

| Category | Count | Interpretation |
| --- | ---: | --- |
| Selected | 517 | Cases in the report |
| Capacity limited | 95 | Could not be evaluated under the endpoint's configured bound |
| Evaluated | 422 | Selected minus capacity limited |
| Passing under the repository classification | 414 | Evaluated cases accepted by the classifier |
| Recorded failures | 8 | Known cases tolerated by that run's baseline |

The gate succeeded because it found no new violations. That result does not establish 517 passing cases. The raw action report and the repository verdict answer different questions. Inspect individual case behavior and closure results before counting a protocol regression. Never infer public package limits from this development endpoint.

For the current runner and workflow, see the [test guide](https://github.com/farbenbuilds/ventiws/blob/main/tests/README.md), [workflow](https://github.com/farbenbuilds/ventiws/blob/main/.github/workflows/autobahn.yml) and [compliance notes](https://github.com/farbenbuilds/ventiws/blob/main/docs/compliance.md).
