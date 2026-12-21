# Performance

Begin with the route you deploy. The public ventiws row includes the TypeScript facade, Node transport and native codec. The development engine row uses a different transport. Keep those rows separate when deciding whether an application benefits.

## Reproduce a comparison

1. Use a clean development shell and record the commit, CPU, operating system, Node version, libc and optimization mode.
2. Run `pnpm build`. The public benchmark loads the built distribution. Building only the native artifact can leave the JavaScript entry point missing.
3. For a short sanity check run `pnpm bench --implementations=ws,ventiws --messages=20000 --repeats=2`.
4. Run `pnpm bench` for the standard matrix. Run `pnpm bench --gate` when a failing comparison should produce a nonzero exit.
5. Preserve `bench/results/report.json` with the environment and revision. Check every row for unavailable implementations.

## Understand the workload

Each client sends one message, waits for the echo and then sends the next. The default sample contains 200,000 round trips at one size. The matrix uses 64 bytes, 1 KiB, 16 KiB and 32 KiB, with compression disabled. The harness interleaves implementations, discards a warm-up repeat and reports the median of three measured repeats.

This measures lock-step echo behavior. It does not answer how many idle connections fit in memory or how well a broadcast service tolerates slow peers. Add a workload matching your application before making a capacity decision.

## Interpret a result

The public comparison divides ventiws throughput by `ws` throughput at the same size. A ratio of 1.0 means equal throughput for this sample. The repository gate uses 0.90 as its threshold. A printed failing verdict can coexist with a successful command when enforcement is disabled.

A missing row is a measurement failure. Check that `dist` exists and the binding loads before investigating performance. Avoid averaging missing samples as zero. Compare both latency and throughput, especially when moving between small control messages and larger binary payloads.

## Current rc.10 measurement

Combined with the rc.10 codec cleanup and hot-path work, a local contract run against pinned `ws` 8.23.3 measured the public `ventiws` leg at 1.065x at 64 B, 1.111x at 1 KiB, 1.340x at 16 KiB and 1.358x at 32 KiB (200,000 round trips, three repeats, Node 24.21.0, linux/x64, AMD Ryzen AI 7 350). The host was not quiet and the 64 B sample spread exceeded 10 percent, so treat these as local validation evidence rather than a durable record; trusted runs on `main` publish the versioned history to the `benchmark-data` branch. This is a measured improvement over `ws`, not a 10x claim.

## Measure size separately

Compare like-for-like release artifacts for the same target. A development checkout contains native caches, an experimental engine addon and TypeScript build output that are absent from a consumer installation. Report addon bytes, package download size and runtime memory as separate quantities.

[Methodology](https://github.com/farbenbuilds/ventiws/blob/main/docs/performance.md) · [Frozen workload](https://github.com/farbenbuilds/ventiws/blob/main/bench/contracts/echo_throughput_v2.env) · [Addon size history](https://github.com/farbenbuilds/ventiws/blob/main/docs/addon-size.md)
