# KofMut performance on SiFuture

What the measurements of 2026-11-23 to 2026-12-03 established, for anyone planning the next performance change. Measured with Kof 0.7.0 on SiFuture `15f8f4a`, its `kof-mut.json` (`maxParallelMutants: 4`, `commandTimeoutMs: 30000`), on an Intel Core i9-14900HX (32 threads) under Linux. The full records are in the tag `agent-records-2026-12` (`git show agent-records-2026-12:.agent/validation/<name>.md`): `stop-budget-performance`, `jvm-short-commands`, `fast-jvm-commands`.

## Where the time goes

Per candidate, from the per phase `timings.tsv` that KofMut writes next to each run's logs (78 Meteor candidates):

| Phase | Share of candidate time |
| --- | ---: |
| `checkCommand` | 36.9% |
| `testCommand` | 62.5% |
| KofMut itself (lock wait, prepare, validate, release, remove) | 0.6% to 0.7% |

- Four slots give a 3.8 to 4.0 speedup, so the slots do run in parallel.
- Each command is much slower inside a run than alone (Meteor check 7.7 s against 1.7 s, test 12.8 s against 3.0 s): four concurrent Kof JVMs load 24 to 26 of 32 threads, and the CPU reaches 91 to 94 °C and throttles.
- Consequence: work inside KofMut (the global lock, release polling) can save at most about 1%. Only less work per project command pays off.

## Results so far

Clean runs, median `reportDurationMs`, `budgetMs: 0`:

| Configuration | Meteor (26 mutants) | BossShot (16 mutants) |
| --- | ---: | ---: |
| Default (A), `balanced` power profile | 59.6 to 60.7 s | 38.4 to 38.6 s |
| `"fastJvmCommands": true` (F), `balanced` | 37.4 s (62.8% of A) | 23.6 s (61.6% of A) |
| The same option through an `env` prefix (C), `balanced` | 37.5 s (61.8%) | 23.6 s (61.0%) |
| C under the `performance` profile | 31.5 s | 20.0 s |

- `fastJvmCommands` (`-XX:TieredStopAtLevel=1` in `JAVA_TOOL_OPTIONS`) halves each `check` and cuts each `test` to about 58%. It also stopped the throttling under `balanced`.
- The `performance` power profile gains another 10% to 16%, but every run then reaches 94 to 100 °C and throttles. Fans at full speed gain only about 3%, less than the spread between sessions.
- `balanced-performance` (EPP `balance_performance`) behaves like `balanced`.

## Compatibility trial

Measured on 2026-12-15, separately from the SiFuture runs: `kof test tests` on the synthetic project of the compatibility trial, same machine, `balanced` profile, two rounds each. Each trial command had a 10 s limit at the time; it is 60 s since 0.5.3.

| Kof | JVM option | Alone, median | 28 in parallel, median | 28 in parallel, maximum |
| --- | --- | ---: | ---: | ---: |
| 0.8.1 | default | 1.4 s | 13.9 and 14.4 s | 15.7 s |
| 0.8.1 | fast | 1.2 s | 3.8 and 3.8 s | 4.3 s |
| 0.7.0 | default | 1.2 s | 10.7 and 13.2 s | 13.7 s |
| 0.7.0 | fast | 1.0 to 1.1 s | 3.2 and 3.7 s | 3.9 s |

- "Fast" is `-XX:TieredStopAtLevel=1`, which the trial commands use.
- The 28 parallel copies approximate the contention of `./scripts/check`; they are not the check itself.

## Warm test compiler

Measured on 2026-12-25: SiFuture `be66fe7`, Kof 0.8.1, its own `kof-mut.json` (`fastJvmCommands: true`, `maxParallelMutants: 4`) without and with `"warmTestCompiler": true`, `scripts/measure-run` with `budgetMs: 0`, three alternating runs per file and configuration, `balanced` profile. Median `reportDurationMs`:

| File | Mutants | Off | On | On / off |
| --- | ---: | ---: | ---: | ---: |
| `ControlKeys` | 70 | 157.3 s | 52.7 s | 34% |
| `Meteor` | 26 | 61.2 s | 34.3 s | 56% |
| `BossShot` | 16 | 37.9 s | 29.1 s | 77% |

- **The runs were not clean.** `foreignCoreMax` was 1.78 to 3.88: one unrelated service used a full core throughout and swap was full. The maintainer accepted them because the question was only whether the time goes down. Each configuration varied by less than 3% between its runs.
- **Do not compare this table with "Results so far".** With the option off, Meteor and BossShot ran slower here than the recorded `fastJvmCommands` results, on another commit and a loaded machine.
- `states.tsv` was identical in the six runs of each file, and all nine runs with the option printed `warmTestCompiler=ready`. On `be66fe7` the sha256 of `ControlKeys` is `8294c46fa55c21a72d65806e44a081f9b8cbabc630b99d77003d0d8611637bf8`; Meteor and BossShot gave the hashes listed under "Identity check".
- The gain grows with the share of killed mutants and with the number of mutants per run: the trial and the compiler warmup cost a fixed few seconds per run, and survivors still run the official commands after the attempt.
- Evidence: `.agent/tmp/perf/warm-test-compiler-2026-12-25/` (ignored by Git, never pruned).

Memory and heap limit, measured on 2026-12-26 on a disposable clone of SiFuture `45a6459` (`fastJvmCommands: true`, `maxParallelMutants: 4`, `commandTimeoutMs: 30000`, `budgetMs: 0`, `balanced` profile), with `scripts/measure-run` and 1 s `/proc/<pid>/smaps_rollup` polling of `kofmut.TestCompilerEntry` on `ControlKeys` (70 mutants) and `ControlKeys + Meteor + BossShot` (112 mutants):

- Without `-Xmx`: no leak (plateaus on 112 mutants), `4.5–5.75 GiB` peak summed PSS (`4.6–5.9 GiB` RSS, max single process `1.55 GiB` PSS, ~99% `Pss_Anon`), `ControlKeys` `36.0–36.5 s` (vs `108.8 s` off).
- `-Xmx768m`: peak summed PSS `2.5–3.0 GiB` (transient single-process peak `1.13 GiB`, ~`2.3 GiB` steady state after GC), `ControlKeys` `37.1 s` (`+3%` on the clean run, `foreignCoreMax` `1.38`), zero OOMs or slot restarts and identical `states.tsv` across 70 and 112 mutants.
- `-Xmx1024m` peaked at `3.30 GiB` PSS; `-Xmx512m` (`2.39 GiB`) and `-Xmx384m` (`2.42 GiB`) hit diminishing returns from non-heap JVM memory while leaving less headroom for larger projects.
- Gap: runs after the first `-Xmx768m` run had `foreignCoreMax` `2.45–6.22`, so their timings are not clean; memory, stability and `states.tsv` identity remain valid. Evidence: `.agent/tmp/perf/warm-test-compiler-memory-2026-12-26/`.

## Mutant schemata

Measured on 2026-12-26 on disposable clones of SiFuture `02be4037` (`fastJvmCommands: true`, `maxParallelMutants: 4`, `budgetMs: 0`, `balanced` profile, Kof `0.8.1`), with `scripts/measure-run` and 0.5 s `/proc/<pid>/smaps_rollup` polling. Evidence: `.agent/tmp/perf/mutant-schemata-2026-12-26/` (source repo manifest unchanged).

| Scope | Mutants | Off | `warmTestCompiler: true` | `mutantSchemata: true` | `foreignCoreMax` |
| --- | ---: | ---: | ---: | ---: | ---: |
| `ControlKeys.kf` | 70 (all Killed) | 167.3 s | 57.3 s | 9.8 s | 1.69 to 3.88 |
| `sifuture/game/` (28 files) | 618 (all Killed) | not re-run | not re-run | 26.8 s | 2.46 |

- `ControlKeys.kf` produced identical `states.tsv` sha256 `8294c46fa55c21a72d65806e44a081f9b8cbabc630b99d77003d0d8611637bf8` across all three runs (matching the earlier `be66fe7` hash).
- On `sifuture/game/` (618 mutants, `schemataCompileMs` 3232 ms, `schemataPass0Ms` 329 ms), 615/618 were killed directly by `mutant schemata` (including `BossSpecial.kf:516:||`); the 3 fallbacks were `Rules.kf` static field initializers (`368`, `662`, `729`). Peak summed PSS was `632.2 MiB` for the compiler (exits before workers start) and `2027.9 MiB` for the worker pool.
- Gap: `foreignCoreMax` stayed above `1.0` (`1.69–3.88`), so timings are indicative rather than clean; parity, kill counts and PSS bounds remain valid.

Measured on 2026-12-27 (KofMut `0.5.1` with grouping-paren fixes, per-file isolation and on-demand unmutated prefix verification) on a disposable clone of SiFuture `2f98fad0` (`fastJvmCommands: true`, `maxParallelMutants: 4`, `budgetMs: 0`, `balanced` profile, Kof `0.8.1`), with `scripts/measure-run`. Evidence: `.agent/tmp/perf/mutant-schemata-0.5.1-2026-12-27/` (source repo unchanged).

| Scope | Mutants | Off | `mutantSchemata: true` | Status | `foreignCoreMax` |
| --- | ---: | ---: | ---: | --- | ---: |
| `WorldScene.kf` | 33 (all Killed) | 80.2 s | 9.7 s | `mutantSchemata=ready` | 1.50 to 1.52 |
| `ControlKeys.kf` | 70 (all Killed) | not re-run | 10.5 s | `mutantSchemata=ready` | 1.89 |
| `sifuture/game/` + `WorldScene.kf` (29 files) | 651 (all Killed) | not re-run | 37.0 s | `mutantSchemata=ready` | 2.51 |

- `WorldScene.kf` matched `states.tsv` sha256 `887237102c442e0c6848dd7254614b011432d9d16aeef0d0526d1d63f2c9547a` (`33/33` killed by `mutant schemata`, `schemataCompileMs` 3231 ms, `schemataPass0Ms` 232 ms).
- `ControlKeys.kf` matched `8294c46fa55c21a72d65806e44a081f9b8cbabc630b99d77003d0d8611637bf8` (`70/70` killed by `mutant schemata`, `schemataCompileMs` 3187 ms, `schemataPass0Ms` 221 ms).
- `sifuture/game/` + `WorldScene.kf` killed `648/651` directly by `mutant schemata` (`schemataCompileMs` 5405 ms, `schemataPass0Ms` 382 ms); the only 3 fallbacks were `Rules.kf` static initializers (`368`, `662`, `729`).
- Gap: `foreignCoreMax` was `1.50–2.51` (above `1.0`), so wall times are indicative while parity, kill breakdown and `mutantSchemata=ready` remain valid.

Measured on 2027-01-01 (KofMut `0.5.4`, which compiles schemata without the generated test `main`) on a disposable copy of the SiFuture working tree over `071c3a0` with 717 tests and its own `kof-mut.json`, scope `sifuture/game/` (37 files), one `kof-mut run` per Kof:

| Kof | Mutants | Status | Killed by `mutant schemata` | `durationMs` |
| --- | ---: | --- | ---: | ---: |
| 0.8.1 | 727 (all Killed) | `mutantSchemata=ready` | 725 | 50.2 s |
| 1.0.0-RC-1 | 727 (all Killed) | `mutantSchemata=ready` | 725 | 78.9 s |

- Mutant ids, states and phases were identical on both versions. Both runs were `incomplete` because `Rivalry.kf` declares a `record`; since 0.5.5, which supports it, the same scope is `complete` on both versions, with the same 727 kills.
- With 0.5.3, a suite of this size gave `Method too large` and disabled the mode.
- Gap: a single run each, without `scripts/measure-run` or a quiet machine, so the difference between the two Kof versions is not established. States with the option off were compared only on the synthetic project of `Run.kf`, not on SiFuture.

## Identity check

Every A, C and F run produced the same sorted `id<TAB>status<TAB>phase` list. On SiFuture `15f8f4a`, the sha256 of `states.tsv` from `scripts/measure-run` is:

- Meteor: `8ade86979bba9d1ff6ee48aa40b9da4f87a8e3099910a3df9edd7db4279d03ee` (26 candidates, all Killed);
- BossShot: `48b239e64e1be1b72602bb9092a8e182e41c3a2a4768a6e21510283a5f762931` (16 candidates, all Killed).

A performance change that keeps these hashes on that commit keeps every mutant's state and phase. On another SiFuture commit, compare the change against an unchanged KofMut instead.

## How to measure

- `scripts/measure-run <launcher> <project> <config> <scope> <budgetMs> <runs> <out>` writes one `runs.tsv` row per run, a `states.tsv` per run and a per second machine monitor. It never writes inside the project. For a source launcher (`<checkout>/bin/kof-mut`) it moves each run's command logs out of the checkout's `.agent/tmp/` into that run's evidence directory as `command-logs/`, so the scratch prune never removes them. An installed launcher's logs stay in its state directory, referenced by `runLogs` in `environment.tsv`.
- Use only clean runs: `foreignCoreMax` under 1, meaning no other process used a full core during the run. An IDE indexing or another agent session doubled run times (BossShot 75 s against 38 s), and the one minute load average did not detect it.
- Alternate the configurations run by run, close the IDE and other sessions, and record the power profile (`powerprofilesctl get`).
- Record the project's `git status --porcelain` and a file manifest before and after, to prove the project was not modified.

## Paths ruled out by the numbers

- Taking work out of the global lock, or skipping release polling: at most about 1%.
- `maxParallelMutants` above 4: the CPU is already saturated and throttling. It would also need a new versioned contract.
- Selecting tests by import graph: 24 of SiFuture's 30 test modules mention `Meteor`.

## Next candidates

- The warm test compiler only speeds up kills. Survivors, timeouts and discards still pay for both official commands, plus the attempt. Keeping a compiler warm for those outcomes would need the official evidence to come from somewhere other than `checkCommand` and `testCommand`, which is a contract change.
- Compile once and run many mutants (mutant schemata: every mutation in one build, an environment variable selects which one is active). This would remove most of the remaining compilation per mutant, warm or not.
- Kof features that cut test work: stop at the first failure, per test coverage, a test name filter, JSON test output.

Measure before deciding, with the method above.
