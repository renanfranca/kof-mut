# Kill mutants through a compiler that stays open

## Purpose and success

A user whose Kof project takes seconds per mutant can set `"warmTestCompiler": true` in `kof-mut.json` and get the same mutant states in much less time. Today every mutant starts new Kof processes for `checkCommand` and `testCommand`, and starting and warming the compiler costs far more than running the tests. With the option, long lived compiler processes compile the tests of each mutant and a short `java` process runs them.

The new path may only **kill** a mutant. Every other outcome goes through the configured commands exactly as today, so `Survived`, `Timeout`, `TestError` and discards never rest on the new path.

Success means both:

1. With the option on, SiFuture's `ControlKeys`, `Meteor` and `BossShot` give the same `states.tsv` as with it off.
2. The option clearly reduces run time.

Both were observed and accepted by the maintainer on 2026-12-25 (Milestone 3).

**Where the work stands.** Milestones 1 to 3 are done on branch `feat/warm-test-compiler`. A review then reproduced one defect and one undocumented difference. Milestone 4 (corrections) is done and committed. What remains is Milestone 5 (documentation and version) and the final validation. Do not rewrite the finished milestones and do not measure again.

## Context and limits

KofMut is a mutation testing tool written in Kof. Read `AGENTS.md` and `.agent/README.md` first. The parts that matter here:

- `src/main/kof/kofmut/Run.kf`: `evaluateSnapshot` runs the baseline, selects candidates and calls `evaluateCandidates`. `evaluateCandidate` writes the mutation into its own project copy (the variant), validates tokens, then runs check and test through `executeCommand`.
- `src/main/kof/kofmut/Evidence.kf`: `executeCommand` and the parsers that turn command output into states.
- `src/main/kof/kofmut/RunResources.kf`: owns every child process group, the sandbox, cancellation and the global budget. `stopCommands` kills all groups listed in `active`.
- `src/main/kof/kofmut/Inputs.kf` (`loadRunConfig`, `LoadedConfig`) and `JsonShape.kf` (`validateConfigShape`, `configuredFastJvm`): configuration. `fastJvmCommands` is the model for an optional JSON boolean.
- `scripts/measure-run`: measures runs and writes `states.tsv`. It finds a run's logs by the text `stdout: <path>; stderr: ` in a mutant's `evidence`.

### Observed while planning (2026-12-25)

Kof 0.8.1, a temporary copy of kof-sifuture `be66fe7`, a throwaway Java program, other sessions active on the machine. Treat times as approximate.

- Four parallel slots with the current commands and the fast JVM option: check 1.6 to 3.2 s, test 3.7 to 6.1 s per run.
- Compiling in an open JVM with `CompilerDriver.compileForTests` and running the result in a child `java`: about 1.0 to 1.4 s plus 0.6 to 0.8 s once warm. The first compilation took about 12 s with four JVMs warming together and the second about 5.5 s.
- 67 evaluations with four slots took 43 to 83 s across all variants tried. The spread came mostly from other load, so these totals do not rank the variants.
- **The compiler is not thread safe.** Four threads in one JVM produced random `Internal compiler error: frame crash` failures in most compilations. One contributor is the unsynchronized static counter in `kof-compiler/src/main/java/dev/kof/compiler/LabelId.java`; others may exist. The same work in sequence never failed.
- **The working directory matters.** SiFuture tests read a project file by relative path. Run outside the project copy, the intact project had 1 failure of 457, which would be a false kill.
- **`-XX:TieredStopAtLevel=1` hurts a long lived compiler.** A run that took about 75 s without it had not finished after 160 s with it. It still suits the short child that runs the tests.
- `compileForTests(Path, Path, Target, Path)`, `setDependencySourceRoots(List)`, `KofProjectConfig.load`, `KofProjectConfig.resolveSourceRoot` and `dev.kof.runtime.KofJvmMain` exist with the same signatures in the Kof 0.7.0, 0.8.0 and 0.8.1 jars.

### Limits

- No change to Kof, to kof-sifuture or to the JSON v1 report schema. Never write in `~/projects/kof-sifuture`; measure on a copy.
- No mutant schemata, per test selection, incremental reuse, Git reading or line ranges.
- JVM target only.
- With the option absent, `null` or `false`, commands, stdout, `timings.tsv` and report stay byte compatible with today, apart from version, times and identities. One accepted exception on stderr: a refused configuration now appends its cause to the `Report destination refused` line.

## Decisions

- **The new path can only kill.** Alternative: trust it for every state. Killing needs positive evidence of a failing test; everything else is confirmed by the project's own commands. Consequence: survivors, discards and timeouts cost slightly more than today, and kills cost much less.
- **Opt in, and documented as such.** `checkCommand` is not run for a mutant killed this way. A mutant that `checkCommand` would reject but the test compilation accepts can therefore be `Killed` instead of discarded, for instance a type error in a file no test imports, or a custom rule in a wrapper.
- **One compiler process per slot, not threads in KofMut's JVM.** Alternatives: one serialized compiler, or isolated class loaders in one JVM. Processes avoid the thread safety problem and can be killed at a deadline, on budget expiry or on INT/TERM through the existing `RunResources`. Consequence: more memory, up to four compiler JVMs. In the planning runs a compiler used up to about 700 MB of heap without a limit.
- **An unusable setup falls back, it does not fail.** If the new path cannot reproduce the official baseline, the run continues with the configured commands and says so. This includes exceptions, which the first implementation missed (Milestone 4). Cancellation and an unconfirmed process cleanup stay fatal: falling back from those would hide them.
- **Grouping test files in one JVM is a documented difference, not something to fix.** `kof test` starts one JVM per test file; the new path runs all of them in one. A mutant that leaves state in memory can make a later file fail, so it is `Killed` where the official commands say `Survived`. The baseline trial cannot detect this, because the intact project passes. Alternative rejected: one JVM per file, which would reduce the gain. Approved by the maintainer on 2026-12-25. SiFuture's own wrapper already groups its test modules, so its identical states do not cover this difference.
- **The time gate was accepted on runs that are not clean.** Approved by the maintainer on 2026-12-25, because what matters is knowing that the time went down. Record the exception together with the numbers; do not call the runs clean.
- **One harness from the list of test files, not a generated entry.** Found while implementing Milestone 1: the compiler resolves `import a.b.C` as a file but treats a one segment import such as `import Suite` as a directory, so an entry cannot import test files that sit directly in the test root (PKG006). `CompilerDriver.compileForTestsSources(List<Path>, Path, Target, Path)` compiles the sorted list of test files into one harness with one `N failed of M tests` line, and exists with the same signature in Kof 0.7.0, 0.8.0 and 0.8.1. Consequence: nothing is written into the project copy for compilation. Test files that declare the same type name cannot share one harness (PKG005), and the trial disables the path for them.
- **Version 0.4.0.** The configuration gains a key, and older installations silently ignore unknown keys, so consumers need a version to check.

## Milestones

### Milestone 1: configuration and a compiler process that reproduces the baseline

Behavior:

- `warmTestCompiler` accepts a JSON boolean or `null`. Any other value returns exit 2 before project commands and before any report, with `warmTestCompiler must be a JSON boolean`.
- When true, and after the official baseline passes, KofMut makes a trial on an intact copy and prints exactly one stdout line: `warmTestCompiler=ready` or `warmTestCompiler=disabled: <reason>`. A disabled run gives the same states and exit as with the option off.

How the new path works:

1. List the `.kf`, `.kof` and `.ptkf` files under the test root of the project copy, sorted. Require exactly one configured `testRoots` item; otherwise disable with a reason.
2. Ask a compiler process to run `compileForTestsSources(files, output, Target.JVM, testRoot)`. Resolve the application source root from the copy's `kof.toml` through `KofProjectConfig`, as `kof test` does in `kof-cli/src/main/java/dev/kof/cli/CmdTest.java`. Use a fresh `CompilerDriver` per request and an empty output directory inside KofMut's sandbox, outside the project copy.
3. Run the result with the working directory set to the project copy: `java -cp <output>:<kof.jar> dev.kof.runtime.KofJvmMain <main class>`. Mirror the flags in `KofStdio.capturedJvmFlags` and the main class rule in `KofCliSupport.findMainClass`. Go through `executeCommand`, so the timeout, budget, logs and group cleanup are the existing ones.
4. The trial is ready only when the compilation succeeds, the child exits 0, exactly one `N failed of M tests` line exists, N is 0 and M equals the official baseline's `executedTests`.

The compiler process:

- The entry class is `src/main/kof/kofmut/TestCompilerEntry.kf`. Start it with KofMut's own `java.home` and class path, so it uses the Kof bound to the invocation. Do not pass it the fast JVM option, and do not let the option reach it through `JAVA_TOOL_OPTIONS` from KofMut.
- It handles one request at a time. The compiler can print to stdout and stderr, so do not parse the process output as the reply. Prefer a response file written under a temporary name and moved atomically, which KofMut polls while checking that the process is alive.
- It starts through `setsid` and is registered in `RunResources.active`, so budget expiry, INT, TERM and final cleanup kill it. It must also exit when its stdin closes, so it never outlives KofMut.
- A compilation is bounded by `commandTimeoutMs` and by the remaining budget. On timeout, crash or invalid reply, kill the process. The affected mutant uses the configured commands, and the slot starts a new process for its next mutant. After two consecutive process failures in a slot, stop using the new path in that slot.

Edits: `JsonShape.kf`, `Inputs.kf`, `Run.kf`, `RunResources.kf`, the new entry, and a new `src/main/kof/kofmut/TestCompiler.kf` for the client side. Check that `scripts/launch`, `Compatibility.kf` and the installer pick up new sources and classes without a hand written list; extend the list if one exists.

Tests in `src/test/kof/kofmut/Run.kf`, tagged `warm-compiler` plus one `check-run-*` queue:

- invalid values, modeled on the `fast JVM commands rejects every value` test;
- a real Kof fixture reports `ready`;
- a project whose tests pass with `kof test` but cannot be grouped in one entry reports `disabled:` and still ends with the states and exit of the option off.

Validate: `kof test src/test/kof/kofmut/Run.kf --tag warm-compiler` exits 0.

### Milestone 2: kill mutants through the new path

In `evaluateCandidate`, after token validation and before `checkCommand`, compile and run the variant when the path is ready. Record `Killed`, phase `test`, only when all of these hold:

- the compilation succeeded;
- the child exited 1 by itself, before its deadline;
- exactly one `N failed of M tests` line exists, with N greater than 0;
- M equals the baseline total;
- the number of case lines starting with `FAIL ` equals N.

In every other case, including a crash without a summary, continue with today's code unchanged.

- Evidence text keeps the existing form `N failed of M executed tests; stdout: ...; stderr: ...` and adds that the warm test compiler produced it. Write its logs as `<index>-warm.stdout` and `.stderr`.
- Limit the child to `5000 + 5 * trial test duration` ms, never above `commandTimeoutMs`. A mutant that loops forever then costs little before the official path classifies it.
- After the attempt, the project copy that `checkCommand` receives must hold only the inputs and the mutation: no generated entry, no compiled output, no file left by the attempt's tests. Recreate the copy when continuing with the official path; survivors are few.
- When the option is on, add `warmCompileMs` and `warmTestMs` at the end of the `timings.tsv` header and rows. When off, keep today's columns.

Tests, same tag:

| Case | Expected | What a wrong implementation would show |
| --- | --- | --- |
| Five operator families, all detected | 5 `Killed`, phase `test`, exit 0, evidence names the warm path, and a wrapper that records calls shows `checkCommand` ran only for the baseline | the path silently unused |
| Mutant that tests accept | `Survived`, exit 1, evidence from `testCommand` | a survivor approved without the project's commands |
| Mutant the compiler rejects (`7 * 0` to `7 / 0`) | in `discardedCandidates`, phase `check`, `no_mutants`, exit 3 | a compile failure counted as a kill |
| Mutant that loops forever | `Timeout` from the official path, no process left | a hang or a false kill |
| Test that reads a project file by relative path | `ready`, and a survivor stays `Survived` | wrong working directory |
| Mutant whose tests write a file into the project | the official commands do not see that file | contaminated copy |
| Compiler process killed during a run | same states as with the option off, exit unchanged | a lost or false state |
| `maxParallelMutants: 4`, at least 12 mutants with mixed outcomes, option on and off | same IDs, states, phases and order | shared compiler state |
| Budget expiry, INT and TERM while compiling | existing statuses and exits (3, 130, 143), no surviving process or sandbox | orphan compiler |

Validate: the same focused command, then `kof test src/test/kof/kofmut/Run.kf --tag check-run-a` and `--tag check-run-b`, all exit 0. Repeat the focused command with Kof 0.7.0 first on PATH.

### Milestone 3: measure and decide (done)

SiFuture `be66fe7`, Kof 0.8.1, its own `kof-mut.json` (which already sets `fastJvmCommands: true` and four slots) with and without `"warmTestCompiler": true`, `scripts/measure-run`, budget 0, three alternating runs per file and configuration, power profile `balanced`. Median `reportDurationMs`:

| File | Mutants | Off | On | On / off |
| --- | ---: | ---: | ---: | ---: |
| `ControlKeys` | 70 | 157269 ms | 52737 ms | 34% |
| `Meteor` | 26 | 61170 ms | 34265 ms | 56% |
| `BossShot` | 16 | 37902 ms | 29149 ms | 77% |

`states.tsv` was identical in the six runs of each file, and all nine runs with the option on printed `warmTestCompiler=ready`. No run was clean: `foreignCoreMax` was 1.78 to 3.88, one unrelated service used a full core throughout and swap was full. Each configuration varied by less than 3% between runs. Evidence: `.agent/tmp/perf/warm-test-compiler-2026-12-25/` (ignored by Git, never pruned).

### Milestone 4: corrections from the review

**A. An exception on the new path must fall back.** Reproduced on Kof 0.8.1 with a copy of `fixtures/detected` whose test runs `System.out.write(255)`: option off gives `complete`, one `Killed`, exit 0; option on gives `error`, exit 2, `Cannot read file: .../warm-trial.stdout`. `kof test` decodes and prints its child's output again, so the official log is always valid UTF-8, while the new path reads the child's raw bytes.

Two places in `src/main/kof/kofmut/Run.kf`:

- `prepareWarmTestCompiler` and `warmTrial`: an exception leaves the whole run in `error`. Print `warmTestCompiler=disabled: <reason>` instead, stop the compiler process started for the trial and continue with the configured commands.
- `evaluateCandidate`: the `catch` around `attemptWarmKill` returns `candidateFailure`, whose failure text also makes `evaluateCandidates` stop every other mutant. Continue to `restoreVariant` and the configured commands instead.

Keep these fatal, exactly as today: the run was cancelled, or `RunResources` closed admission. `terminateOwnGroup` closes admission when it cannot confirm that a process group ended; falling back then would turn that error into `Pending` mutants. In both cases rethrow or return the original error.

A slot whose `compile` throws must go through `WarmTestCompiler.fail`, so its process is stopped and the slot is not lost. Do not try to decode invalid bytes: falling back is enough.

Tests in `src/test/kof/kofmut/Run.kf`, tagged `warm-compiler` plus one `check-run-*` queue, written before the correction and seen failing:

| Case | Expected | What today's code shows |
| --- | --- | --- |
| Test always writes byte 255 to stdout, then passes on the intact project | exactly one `warmTestCompiler=disabled: ` line; same exit, states and phases as with the option off | `error`, exit 2 |
| Test writes byte 255 only when `sum(2, 3)` is not 5, then asserts it is 5 | `ready`; `Killed`, phase `test`, exit 0, evidence from `<index>-test.stdout` and without `warm test compiler` | a run ended by the failure |

**B. The budget test must not depend on machine speed.** The last `warm-compiler` test gives the `budget` scenario 1500 ms to start KofMut, pass the baseline and start the compiler. Under load the budget can expire first and the test fails with no defect. Give it a wider budget, for example 8000 ms, and keep the compilation pending by sending `SIGSTOP` to the compiler process as soon as it appears; `markedProcesses` and the `kofmut.TestCompilerEntry` argument already identify it. `KILL` still ends a stopped process. Assert that a process was in fact stopped. Expected results do not change: `incomplete`, exit 3, no process and no sandbox left.

Validate: `kof test src/test/kof/kofmut/Run.kf --tag warm-compiler` exits 0 with 12 tests on Kof 0.8.1, and again with Kof 0.7.0 first on PATH.

### Milestone 5: documentation and version

Every page exists in English and in Brazilian Portuguese (`.pt_BR.md`); change both.

- `docs/cli.md`: add the field to the configuration table, to the sentence about the optional `null` exception and to the sentence about non boolean values. Add a paragraph next to the `fastJvmCommands` one with: what it does, the `ready` and `disabled: <reason>` lines, the fallback, the JVM only limit, the single `testRoots` item, and the memory cost of one compiler process per slot. "Commands must check and test the selected scope" stays true.
- The same paragraph states the two differences from the configured commands, both only for `Killed`:
  1. `checkCommand` does not run for a mutant killed this way, so a mutant that only `checkCommand` rejects can be `Killed` instead of discarded.
  2. All test files run in one JVM, so a mutant that leaves state in memory can fail a later test file and be `Killed` where separate files would let it survive. Advise comparing the states with and without the option before relying on it.
- The definition of `Killed` requires an approved check in `docs/operators.md`, `docs/report-format.md` and `docs/llm-guide.md`. State the exception in each and link to the `docs/cli.md` paragraph instead of repeating it.
- `VERSION` becomes `0.4.0`, with the current version in `README.md`, `docs/cli.md` and `docs/report-format.md` (example and field table). **Keep `0.3.1` in `docs/installation.md`:** it names the first version that supports Kof 0.8, a historical fact. Change `VERSION` only while no test is running.
- `.agent/README.md`: the compiler is not thread safe, so each slot has its own process; that process must not get the fast JVM option; test output on this path is raw bytes. Name `warmTestCompiler` as another key that older installations silently ignore.
- `.agent/performance.md`: the Milestone 3 table with commit, Kof version, configuration and the states hash of `ControlKeys` (`8294c46fa55c21a72d65806e44a081f9b8cbabc630b99d77003d0d8611637bf8`; the other two match the hashes already there). Say that the runs were not clean, why, and that the maintainer accepted them. Say that BossShot and Meteor ran slower with the option off than the recorded `fastJvmCommands` results, so the two tables must not be compared. Update "Next candidates" where this work changes it.
- Delete this plan in the final commit, as `AGENTS.md` requires.

## Progress

- [x] Planning measurements and API check.
- [x] Milestone 1: configuration, compiler process and trial. `kof test src/test/kof/kofmut/Run.kf --tag warm-compiler` passed 3 of 3 (2026-12-25). The compiler process is `kofmut.TestCompilerEntry` in `src/main/kof/kofmut/TestCompilerEntry.kf`; it reads the `kof test` child flags from `KofStdio.capturedJvmFlags` by reflection. A configuration refusal now appends its cause to the `Report destination refused` line, so `warmTestCompiler must be a JSON boolean` reaches the user. Kof code generation pitfalls met: `for-in` over a `java.util.List` returned by Java, `return` of a nullable inside `try/finally`, `String.getBytes(Charset)`, `null` assigned to a field, and on 0.7.0 a `Class.forName(...)` call chain and overloaded constructors.
- [x] Milestone 2: kills through the new path. On 2026-12-25 `--tag warm-compiler` passed 10 of 10 on Kof 0.8.1 and on 0.7.0, `--tag check-run-a` 33 of 33 and `--tag check-run-b` 31 of 31. Surviving processes are found by an environment marker in `/proc/*/environ`; the sandbox by `-Djava.io.tmpdir`. Temporarily skipping the variant restore made the survivor test fail with `[clean, dirty]`, so that test proves the clean copy.
- [x] Milestone 3: measured on 2026-12-25 and accepted by the maintainer with runs that are not clean.
- [x] Review of Milestones 1 to 3 (2026-12-25): exception defect and grouping difference reproduced; no other correction requested.
- [x] Milestone 4: corrections. Both new tests failed first for the expected reason (`error`, `Cannot read file: .../warm-trial.stdout` and `.../0-warm.stdout`), then `--tag warm-compiler` passed 12 of 12 on Kof 0.8.1 and on 0.7.0 (2026-12-25). The tests write byte 255 followed by a newline: without the newline the official `kof test` output puts U+FFFD before `PASS` and the official baseline itself fails. An exception on the new path is fatal only when `RunResources.fallbackAllowed()` is false (cancelled or admission closed); `compileOrFailSlot` sends a throwing slot through `WarmTestCompiler.fail`. The budget scenario now has 8000 ms and stops the compiler process with `SIGSTOP`.
- [ ] Milestone 5: documentation and version.
- [ ] Final validation.

## Risks

- **False kill.** The most harmful error, because it hides a weak test. Controlled by the strict kill rule, the baseline trial, the project working directory and the identity gate. The two known differences are documented instead of prevented.
- **Tests that interfere when grouped.** All test modules run in one process. The trial must give the official test count with zero failures, or the path is disabled. A project that only passes when its files run separately is therefore disabled. A mutant can still introduce interference that the trial cannot see; see Decisions.
- **Internal compiler API.** `CompilerDriver` can change in a new Kof. KofMut already depends on the compiler's lexer and parser, and its automatic recompilation fails with an explicit message when an API disappears.
- **Load sensitive tests.** `.agent/README.md` lists the known ones. Rerun a failure before treating it as a regression, and report it either way.

## Validation

Final commands, in order. All must exit 0 on the final tree, with no code change afterwards:

```bash
kof test src/test/kof/kofmut/Run.kf --tag warm-compiler
PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
git diff --check
```

The `check-run-a` and `check-run-b` results in Progress are older than the last code edits, so they do not replace this validation. `./scripts/check` takes about 17 minutes per Kof version; run it with nothing else heavy on the machine. If a background launch is needed, wrap it in `env --default-signal=INT,QUIT`.

Before delivery, give in the final report, ready to use as the pull request description, for each row of the Milestone 2 and Milestone 4 tables and for Milestone 3: the command, the observed result and where the evidence is. Check the expected value against its source separately from checking that the test proves it:

- states and exits: `docs/report-format.md`;
- discard rules: `docs/operators.md`, section "Discarded candidate";
- the test protocol and working directory: `kof-cli/src/main/java/dev/kof/cli/CmdTest.java` in `~/projects/kof`.

State any criterion that was not verified. Do not report it as satisfied.
