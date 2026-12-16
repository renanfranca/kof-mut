# Run the compatibility trial commands with the fast JVM option

## Purpose and success

Before the first evaluation with a given Kof, KofMut runs two internal mutation trials (`killed` and `survived`) on a tiny synthetic project. Each trial runs four project commands (`kof check` and `kof test`, for the baseline and for one mutant), each limited to 10 s. On a loaded machine `kof test` exceeds that limit, so a healthy Kof is refused with `compatibility killed verification failed` and exit 2. It also makes `./scripts/check` fail at random, which hides real defects.

Success: the trial commands run with the existing `fastJvmCommands` option, so they stay well under 10 s at the load that `./scripts/check` creates. The limits (10 s per command, 25 s per trial, 30 s per probe, 90 s in total) and everything the trials verify stay the same. Projects evaluated by the user are not affected: their own `fastJvmCommands` still decides for them.

## Context and limits

- Precondition: pull request #17 (`fix/kof-08-compatibility`) is merged. This work starts from an updated `main`, on its own branch. If #17 is not merged, stop and ask.
- `src/main/kof/kofmut/CompatibilityProbe.kf:7` declares `CompatibilityConfig`; line 47 writes the trial's `kof-mut.json` from it, with `commandTimeoutMs` 10000 and `budgetMs` 25000.
- `fastJvmCommands: true` already exists (`docs/cli.md:111`). `executeCommand` (`src/main/kof/kofmut/Evidence.kf:27`) then adds `-XX:TieredStopAtLevel=1` to `JAVA_TOOL_OPTIONS`, keeping an inherited value and skipping it when that value already sets the option. The option limits the JVM to its fast first compiler; program behavior is the same.
- The JVM announces the option on stderr (`Picked up JAVA_TOOL_OPTIONS: ...`). The trial reads `kof check --json` from stdout, so this does not disturb it.
- Files under `src/main/kof` are part of the approval identity (`compatibilityInputs` in `src/main/kof/kofmut/launch/Compatibility.kf`). Existing approvals are therefore prepared again once, with no extra code.
- Do not change any time limit, retry a trial, or change queue parallelism. Do not change `VERSION`.

### Measurements made during planning (2026-12-15)

Full `./scripts/check` on Kof 0.8.1: three of four runs failed, including a control on `c9d21b5`. Most failures were a trial `kof test` stopped at 10 s.

The trial's synthetic project, `kof test tests`, i9-14900HX with 32 threads, `balanced` profile, two rounds each. The 28 parallel copies approximate the check's contention; they are not the check itself:

| Kof | Option | Alone, median | 28 in parallel, median | 28 in parallel, maximum |
| --- | --- | ---: | ---: | ---: |
| 0.8.1 | default | 1.4 s | 13.9 and 14.4 s | 15.7 s |
| 0.8.1 | fast | 1.2 s | 3.8 and 3.8 s | 4.3 s |
| 0.7.0 | default | 1.2 s | 10.7 and 13.2 s | 13.7 s |
| 0.7.0 | fast | 1.0 to 1.1 s | 3.2 and 3.7 s | 3.9 s |

## Decisions

- **Use the fast JVM option instead of raising the 10 s limit.** Raising it was the alternative, but four slow commands would then hit the 25 s trial budget or the 30 s probe limit, so several documented limits would have to grow. The option reduces the work that causes the timeout and keeps the documented contract. Consequence: the trial no longer exercises the JVM's optimizing compiler. That is acceptable, because the trial verifies Kof's and KofMut's behavior, not the JVM's compilers.

## Risks

- **This may not remove every random failure.** The control run also showed a preparation exceeding 90 s and a missing candidate source, both in "confirmed evaluation with budget zero can exceed ninety seconds", and an earlier run hit a 30 s wait in an install test. Compilation is not changed here. Report what remains; do not widen the scope.
- **A lower bound in an existing test gets closer.** "slow compilation and mutation trials retain real behavioral approval" (`src/test/kof/kofmut/Cli.kf:1211`) requires each trial to last more than 8500 ms. It injects 1.5 s into each of four commands, and the commands themselves take about 3 s when idle, so about 9 s is expected. If the focused run on an idle machine lands under 8700 ms, raise `KOF_MUT_TEST_COMMAND_DELAY` slightly (for example to `1.8`). Do not lower the bound: it proves that a trial may outlast the old budget.

## Milestones

### 1. Trial commands use the fast JVM option

Start with the test, and see it fail before changing the product code.

- `src/test/kof/kofmut/Cli.kf`, test "slow compilation and mutation trials retain real behavioral approval" (tag `compatibility-limits`): after the first successful invocation, find the trial logs under `<project>/.agent/tmp/m6/*/execution/*/` named `baseline-check.stderr`, `baseline-test.stderr`, `0-check.stderr` and `0-test.stderr`. Assert that there are exactly eight and that each contains `-XX:TieredStopAtLevel=1`. Extending this test avoids another full preparation.
- `src/main/kof/kofmut/CompatibilityProbe.kf`: add `Bool fastJvmCommands` to `CompatibilityConfig` and pass `true` at line 47.

Acceptance (planned checks):

1. Every trial command receives the option. Source: this plan's purpose and `docs/cli.md:111`. Proof: the new assertion. It must fail on the unchanged product code because the option is missing, not because files are missing.
2. The trials still detect a behavior change. With `return "arithmetic"` replaced by `"wrong-family"` in `Frontend.kf`, preparation exits 2 with `compatibility killed verification failed`, and restoring the source lets the retry succeed. Existing proof: "compilation alone cannot approve a frontend behavior change and retry repairs it" (`Cli.kf`, tag `startup-optimization`).
3. The user's commands are unaffected: without `fastJvmCommands`, they do not receive the option. Existing proof: "fast JVM commands reaches every project command environment and leaves stdout and report keys unchanged" (`src/test/kof/kofmut/Run.kf:2380`, tag `fast-jvm`); its `<unset>` reference and `absent-heap` case assert the exact environment each command saw, so a leak fails them.

Focused validation, on Kof 0.8.1 and on Kof 0.7.0, each expected to exit 0:

```bash
kof test src/test/kof/kofmut/Cli.kf --tag compatibility-limits
kof test src/test/kof/kofmut/Cli.kf --tag startup-optimization
kof test src/test/kof/kofmut/Run.kf --tag fast-jvm
```

### 2. Documentation

- `docs/cli.md:181` and `docs/cli.pt_BR.md:181`: next to the sentence about the 25 s trial budget and the 10 s command limit, state that trial commands run with `-XX:TieredStopAtLevel=1` in `JAVA_TOOL_OPTIONS`, under the same rules as `fastJvmCommands`, and that this does not change the configured project commands. Keep both languages equivalent.
- `.agent/README.md:29`, the note on the slow compilation test: rewrite it to the new state, saying that trial commands use the fast option and why. Keep the advice on reading `timings.tsv` and on the `compile exceeded` line that another test triggers on purpose.
- `.agent/performance.md`: add the table above as a short section on the compatibility trial, with the method and its limit (28 parallel copies, not the check itself).

Acceptance: the limits stated in both `docs/cli*.md` files still match the code, and the documents describe the state, not the history.

## Progress

- [x] Milestone 1: failing assertion observed (option missing from `baseline-test.stderr`), then the option added
- [x] Focused validation on Kof 0.8.1: three commands exit 0, trials 9733 and 9310 ms
- [x] Focused validation on Kof 0.7.0: three commands exit 0, trials 9775 and 8901 ms
- [x] Milestone 2: documentation in both languages and maintainer notes
- [x] Final validation on Kof 0.8.1, run 1: nine queues exit 0, slow trials 16491 and 14853 ms
- [x] Final validation on Kof 0.8.1, run 2: nine queues exit 0, slow trials 20920 and 16778 ms
- [x] Final validation on Kof 0.7.0: nine queues exit 0, slow trials 16581 and 15339 ms
- [ ] Commit the change, then remove this ExecPlan in its own commit on the same branch (`AGENTS.md`)

## Validation

Close other heavy work first, and record `uptime` and `powerprofilesctl get` before each run. Run one check at a time. If a script starts a check in the background, use `env --default-signal=INT,QUIT` (`.agent/README.md`).

Run this twice, because the failure was intermittent:

```bash
PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

Run this once:

```bash
PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

Confirm the selected Kof with `kof version` under the same `PATH` before each run.

Expected: all nine queues exit 0 in the three runs, and no trial command reaches 10 s.

If a run fails:

- If a trial command was stopped at 10 s, the change did not achieve its purpose. Stop and report its `timings.tsv`.
- If one test fails for another time limit, rerun only its queue under the same Kof. If it passes, continue, and report both results and the evidence.
- For anything else, stop and report before committing.

In the final report, give the exit status of every queue per run, the trial durations printed by the slow compilation test, and any criterion left without proof. Two passing runs reduce the doubt; they do not prove that the intermittent failure is gone.

Gap: passing tests delete their disposable projects, so no `timings.tsv` from the final runs remains. That no trial command reached 10 s is inferred: a stopped command makes its trial, and the test that needs the approval, fail.
