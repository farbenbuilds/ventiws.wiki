# ventiws wiki

Companion notes for [ventiws](https://github.com/farbenbuilds/ventiws). The
repository documents remain the source of truth.

## Guides

- [Run a Hono WebSocket echo server](https://github.com/farbenbuilds/ventiws/wiki/Hono)
- [Examples](https://github.com/farbenbuilds/ventiws/blob/main/examples/README.md)
- [README](https://github.com/farbenbuilds/ventiws/blob/main/README.md)
- [Architecture](https://github.com/farbenbuilds/ventiws/blob/main/CODEBASE.md)
- [Contributing](https://github.com/farbenbuilds/ventiws/blob/main/CONTRIBUTE.md)
- [Coding conventions](https://github.com/farbenbuilds/ventiws/blob/main/CODING_CONVENTION.md)
- [Tests](https://github.com/farbenbuilds/ventiws/blob/main/tests/README.md)
- [Performance](https://github.com/farbenbuilds/ventiws/blob/main/docs/performance.md)
- [Security](https://github.com/farbenbuilds/ventiws/blob/main/SECURITY.md)

## Maintaining the project

After every update, check the affected wiki pages against the merged change.
Update instructions, links, and examples so readers can reproduce the current behavior.

When testing Git operations from a linked worktree, isolate each fixture from
the hook's Git environment. [The release-notes regression test](https://github.com/farbenbuilds/ventiws/pull/81)
checks that running the fixture leaves the outer repository's branch, tags,
and working files intact.
