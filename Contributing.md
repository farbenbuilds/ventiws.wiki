# Contributing

Use a checkout when changing ventiws itself. Use an isolated example when checking how an application consumes a published version. The two can otherwise appear to test the same change while resolving different packages.

## Prepare the checkout

1. Open a development shell with `nix develop` or `nix develop .#musl` for the musl shell. The checkout's flake defines the toolchain. The current tree uses Zig 0.17.1, upstream `napi-zig` pinned to the `zig-0.17` branch commit, and `nixos-unstable` with zig-overlay in `flake.nix`.
2. Run `pnpm install --frozen-lockfile` and `pnpm build`. The first native build can be lengthy. Retain the generated native caches across incremental builds.
3. Confirm which artifact your test loads. The codec is published per platform, with Windows x64's addon bundled in the main `ventiws` package as `dist/ventiws-win32-x64.node`. The additional development addon exercises the native engine path.
4. Read the [architecture](https://github.com/farbenbuilds/ventiws/blob/main/CODEBASE.md), [coding conventions](https://github.com/farbenbuilds/ventiws/blob/main/CODING_CONVENTION.md) and the [test ownership guide](https://github.com/farbenbuilds/ventiws/blob/main/tests/README.md) for the subsystem you are changing.

## Decide where to work

| Behavior | Starting point |
| --- | --- |
| HTTP request options, redirects or upgrade rejection | `src/compat/client` and `src/compat/server` |
| Message representation, callbacks and socket state | `src/compat/socket` and `src/compat/events` |
| Compression negotiation | `src/compat/extensions` |
| Package selection and native handles | `src/binding` |
| Framing and parsing | `src/engine/codec` |
| Target list and published artifacts | `src/builds` and the matching loader tests |

## Make the change test-first

Write the smallest regression in the layer that owns the behavior. Run it against the unmodified implementation and explain why it fails. A missing dependency or unrelated compile error does not demonstrate a behavioral regression. Implement the change, rerun the focused check and then verify neighboring paths.

For compatibility changes, use the pinned `ws` peer where possible. For native code, check peer-controlled lengths before using them to index or allocate storage. Preserve capacity bounds and document ownership across the native boundary.

When a test creates a temporary Git repository, remove inherited repository settings from its subprocess environment. A linked-worktree hook can otherwise redirect a fixture's commits or tags into the parent checkout. [PR #81](https://github.com/farbenbuilds/ventiws/pull/81) includes the regression and the isolation check.

## Verify and hand off

Run `pnpm typecheck`, `pnpm test` and the relevant [specialized suites](https://github.com/farbenbuilds/ventiws/wiki/Testing-and-Autobahn). Before committing, run `pnpm lint`, `pnpm format:check` and `pnpm exec lefthook run pre-commit --all-files`. Keep the commit hooks enabled.

Describe the observable change, evidence, compatibility impact and unresolved risks in the PR. Assign an owner, choose topic labels and confirm the intended release label. The repository's [contributor guide](https://github.com/farbenbuilds/ventiws/blob/main/CONTRIBUTE.md) and [automation guide](https://github.com/farbenbuilds/ventiws/blob/main/CI_CD_PIPELINE.md) govern release and publication.

## Review dependency updates

[Dependabot](https://github.com/farbenbuilds/ventiws/blob/main/.github/dependabot.yml) checks GitHub Actions, the root pnpm project and each of the five standalone examples on Mondays at 06:00 UTC. Minor and patch versions are grouped within each configured project. Security updates can arrive outside the weekly schedule.

Check the affected workspace before reviewing the lockfile. A root dependency change needs a frozen installation and the repository checks. An example dependency change needs an installation and smoke test inside that example. For workflow changes, inspect the action permissions, inputs and outputs.

The configuration assigns updates to Coder-Blue and applies `release:skip` plus `dependencies` (and `javascript` for npm packages). Check the labels before merging. After a security fix lands, confirm that GitHub marked the alert fixed. [PR #84](https://github.com/farbenbuilds/ventiws/pull/84) updated the Vite development dependency to 8.3.7 through the root lockfile.

## Coordinate an agent-assisted change

Use the [agent directory](https://github.com/farbenbuilds/ventiws/blob/dabaaa767bc2b465ff7054fd3809f082cb409104/AGENT_DIRECTORY.md) from [PR #99](https://github.com/farbenbuilds/ventiws/pull/99) to find the matching roles in Codex, OpenCode, Claude Code and Antigravity. The configuration lives in the checkout. Run `sh scripts/check_graphify_integrations.sh` there to check the project files. To confirm a running client can reach the graph, ask it to trace a relationship you know, such as a public send call reaching the codec.

1. Ask the Architect to identify the observable behavior, affected files and verification commands.
2. Give each file one Developer. Write a failing test first. For a compatibility change, exercise the same scenario with the pinned version of `ws`.
3. Have an independent Reviewer inspect the diff and the failure the test reproduces. Return findings to the Developer.
4. Have the Integrator check the combined result, record which commands passed and update the affected wiki pages. Include the relevant guide in the pull request so a human reviewer can check it against the code.

## Keep the wiki current

After every update, compare the affected guides with the merged behavior. Refresh instructions, examples, error descriptions and platform tables where needed. Verify the rendered links and commands. Label development-only material explicitly. A planned dependency migration belongs in a change proposal until the code and release support it.
