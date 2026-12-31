# Allocator default (evidence)

- **Default: system allocator.** The estate bench harness treats the system
  allocator as the G0 baseline and mimalloc as the G1 bar
  (`alloc-suite/crates/alloc-bench/Cargo.toml:31` — `global-mimalloc =
  ["dep:mimalloc"]`; `:3` "Pre-registered allocator benchmark harness:
  mimalloc-bench-derived workloads").
- **Measured (G0, system, single-thread, ws-nightly):** committed at
  `alloc-suite/results/ws-nightly-st/g0a/iai.txt` — churn_st 30 ns/op,
  larson_t1 32 ns/op, sh6bench 82 ns/op, malloc_large 552386 ns/op,
  suite_peak_rss 526856 kB; calibration pair `cal_a.txt`/`cal_b.txt`
  (calibration drift >2% voids a pair — `alloc-bench/src/main.rs:5-9`).
- **G1 (mimalloc) A/B: not yet recorded** — no g1 results committed as of
  2026-12-31; the A/B switch exists in the harness but the measured bar is
  pending. **PARTIAL:** default stays system until G1 lands.
- No jemalloc anywhere in `alloc-suite/crates` (grep, 2026-12-31).
