# Harden supervise signal cleanup and diagnose two load sensitive tests

## Purpose and success

`scripts/supervise` wraps every public `kof-mut` invocation, both from the checkout (`bin/kof-mut:4`) and installed (`scripts/installed-launch:25`). Its cleanup has the two defects that PR #11 removed from `install.sh`:

1. `await_jvm_shutdown_hook_for_detached_commands` (`scripts/supervise:16`) runs `$(date +%s%3N)` inside the EXIT trap. When INT or TERM interrupts the readiness loop `read -r -t 0.1 -u8` (`scripts/supervise:55`), bash 5.3.9 can then crash with SIGSEGV and the invocation exits 139 instead of 130 or 143. In the `install.sh` mock of PR #11, that pattern crashed in 371 of 800 runs in the blocked `setsid` window and 784 of 800 after `setsid`, under CPU contention.
2. After `KILL` it waits only for the group leader (`wait "$KOF_MUT_CHILD"`), so other members of the killed group can still be exiting when the invocation returns.

After this work:

- an INT or TERM that reaches `kof-mut` while it starts its child (during `setsid` or the readiness loop) returns 130 or 143, never 139, and leaves no active member of the child's session;
- the cleanup wait keeps its 2 second bound under any locale;
- a public test covers early INT and TERM through `bin/kof-mut`, which no test covers today;
- the two tests that failed only with extra load have a recorded, evidence based diagnosis and print enough evidence to diagnose their next failure. No deadline or product limit changes here.

## Context and limits

- Validation environment (`.agent/README.md`, "Kof compatibility"). `kof version` must print `kof 0.7.0`:

  ```bash
  export PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
         KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
         LC_ALL=C.UTF-8
  ```

- Background launches: wrap every command started with `&` from a script in `env --default-signal=INT,QUIT`. Otherwise SIGINT and SIGQUIT are ignored and every INT/TERM test fails for the wrong reason (`.agent/README.md`).
- Bash pitfalls (`.agent/README.md`, "Two bash pitfalls in signal cleanup"):
  - no `$(...)` anywhere on the cleanup path;
  - time with `${EPOCHREALTIME//[!0-9]/}`, which is in microseconds, so the 2000 ms bound becomes 2000000;
  - never use `${EPOCHREALTIME/./}`, which breaks under comma locales.
  - Reference implementation: `await_killed_group_exit` in `install.sh:17`.
- `/usr/bin/mkdir` is uutils and is not a lock; fixtures use `flock`.
- Kof `assert` messages must be literals. Dynamic evidence goes through `cliAssertEvidence` (Cli.kf), `runAssertEvidence` (`Run.kf`) and `installAssertEvidence` (`Install.kf`). Kof has no test name filter, so select by tag.
- `supervise` is part of the launcher identity (`scripts/launch:39`, `src/main/kof/kofmut/launch/Compatibility.kf:207`, `InstallInputs.kf:8`). Editing it makes the next launch prepare again; this is expected and needs no code change.
- Forbidden without a user decision:
  - loosening any assertion or test bound;
  - adding retries;
  - raising any timeout;
  - changing a documented product limit: the 10 s per command and 25 s per trial of the compatibility probe (`docs/cli.md:181`, `src/main/kof/kofmut/CompatibilityProbe.kf:47`), the 2 s shared cleanup deadline (`docs/cli.md:153`), the bound `timeout + 3500` (`.agent/README.md`), or the 5500 ms bound in `Run.kf:1850`.
  - If the evidence calls for one, record it and report it; do not make it.

### Diagnosis already gathered during planning (read only observations, 2026-12-05)

Both failures happened in the same full check on 2026-12-04 at about 15:05 local time, run with extra load during PR #11. Their outputs are in `.agent/tmp/check-d302eb74-7318-4e1e-8fcc-a294012519ee/` (`cli-a.out`, `run-a.out`). Scratch older than 7 days is pruned, so these paths expire around 2026-12-11; copy them outside the checkout before relying on them.

- **"slow compilation and mutation trials retain real behavioral approval"** (`Cli.kf:1127`, tags `compatibility-limits`, `check-cli-a`):
  - It did **not** fail on the 30 s compile deadline. That message in `cli-a.out` belongs to the preceding test, which triggers it on purpose and passed.
  - The failure was `preparation contracts failed: compatibility killed verification failed`. The retained evidence (`.agent/tmp/launcher-14442326242247868778/project with spaces/.agent/tmp/m6/2de41725-7078-42bb-bd36-f3b0f7be5f49/`) shows:
    - the internal mutation trial classified its only candidate as `Timeout`, not `Killed`;
    - its `timings.tsv` has baseline `testMs=9198` and candidate `testMs=10002`, against the probe's fixed `commandTimeoutMs: 10000`.
  - The test adds 1.5 s to every probe `check` and `test` (`KOF_MUT_TEST_COMMAND_DELAY`, `Cli.kf:1137`), so under load the trial's `kof test` has about 8.5 s of real time left.
  - Passing runs in other checks printed trial `durationMs` of 19238 to 23141 ms, against the test's `< 25000` bound and the probe's 25 s trial budget. Both margins are thin under load.
- **"persistent cleanup failure shares one deadline across concurrent callers and cannot approve"** (`Run.kf:1830`, tags `parallel`, `budget`, `check-run-a`):
  - It failed in the bounded case (`budgetMs: 2500`) at the literal `assert(report.durationMs < 5500)` (`Run.kf:1850`). The retained report (`.agent/tmp/m3f/observations/four-active-8168632923223285437/report.json`) has `durationMs: 5565` and every other expected field.
  - Timeline from that report and its ready files:
    - run start 1796407472.504 s;
    - four blocked tests ready at about +1.88 s;
    - budget expiry at +2.5 s;
    - shared cleanup deadline at +4.5 s;
    - end at +5.565 s.
  - So the deadline was not restarted (that would end at +6.5 s or later, which the `waitFor(6500)` check guards). About 1.07 s of work after the deadline (cancellation, joins, sandbox removal, publication) exceeded the 1000 ms margin.

## Milestones

### 1. Measure the supervise risks in an isolated replica

Do this before changing `scripts/supervise`. Build a mock outside the checkout, in `$CLAUDE_JOB_DIR/tmp` or another scratch directory:

- **Pieces:**
  - a copy of `scripts/supervise`;
  - a fake command in place of `scripts/launch` that starts a child process (for example a `sleep` and a busy loop) in its group and waits;
  - a fake `setsid` first on PATH that blocks like `src/test/fixtures/install-setsid` (writes `.pid` and the ready file, waits for `.continue`, then `exec /usr/bin/setsid "$@"`).
- **Two signal windows:**
  - `setsid`: the signal arrives while the fake `setsid` blocks, before the child registers;
  - `ready`: the child already ran `setsid`, and the signal arrives while supervise is in the `read -t` loop. To hold supervise there, have the fake `setsid` call the real one and delay the child's readiness `printf`, or use a short busy wait.
- **Contention:**
  - 8 parallel workers pinned with `taskset` to 4 CPUs, together with 4 `while :; do :; done` busy loops on the same CPUs;
  - workers under `nice -n 10`;
  - everything under `env --default-signal=INT,QUIT`;
  - stop if memory goes above 70%.
- **Per run, record:**
  - the exit status (130, 143 or 139);
  - whether any member of the child's session is non zombie right after supervise returns (`/bin/ps -o pid,stat,args --sid <child>`).

Measure 3 variants with the same harness, at least 800 runs per window and variant:

| Variant | Content | Expected if the hypotheses hold |
| --- | --- | --- |
| original | `scripts/supervise` as on `main` (`e150efa`) | some exits 139 in at least one window; possibly live members after return |
| timing only | `$(date +%s%3N)` replaced by `${EPOCHREALTIME//[!0-9]/}`, bound 2000000 | 0 exits 139 |
| full fix | timing fix plus the post KILL group wait of milestone 3 | 0 exits 139 and 0 live members after return |

- **Copy:** keep the harness and a summary table in a directory that survives the job, for example `~/.local/state/kof-mut-dev/supervise-mock/`. Record that path in Progress. Never write inside the checkout except under `.agent/tmp/`.
- **Time cap:** about 2 hours of machine time.

Acceptance:

- Progress records each variant and window with its counts of exit 130, 143 and 139 and of live members.
- If the original never exits 139 and never leaves live members, record "not reproduced" with the attempts and contention. Still apply the timing fix, as preventive (same reasoning as PR #11), and state that in the PR.

### 2. Public test for early INT and TERM through `bin/kof-mut`

Add a test to `src/test/kof/kofmut/Cli.kf`, modelled on `Install.kf:499` ("early INT and TERM cancel both unregistered children and children awaiting setsid").

- **Tags:** `supervise-early`, plus the queue tag `check-cli-b` or `check-cli-a`, whichever is shorter today (see the per queue times in the last check). Every test must keep a queue tag, because the coverage guard in `scripts/check` fails otherwise.
- **Scenario:** a disposable project with `controlledPath`. Copy `src/test/fixtures/install-setsid` to `<project>/toolchain/setsid`, so supervise's `setsid` blocks before the child registers.
- **Window `setsid`:** for each signal (INT, TERM):
  1. start `bin/kof-mut --version` with `KOF_MUT_SCHEDULE_READY=<ready>`;
  2. wait for the ready file and read the child PID;
  3. send the signal to the `kof-mut` process;
  4. create `<ready>.continue`.
- **Assertions, all through `cliAssertEvidence` with exit status, stderr and a `ps --sid <child>` table:**
  - exit 130 for INT, 143 for TERM, within 5 s;
  - no non zombie member in the child's session at the moment of the check, with no polling;
  - a following `bin/kof-mut --version` exits 0 and prints `KofMut 0.1.0`.
- **Window `ready` (signal during the `read -t` loop):** include it only if the fixture can hold supervise there deterministically through public inputs. If it cannot, record that in Progress, and rely on the mock of milestone 1 for that window.
- **Honest limit:** without contention, the crash is rare, so this test can pass on the original `supervise`. Run it on the original and record the result. The mock of milestone 1 is the proof of the fix; this test guards the exit status and session contract.

Validation: `kof test src/test/kof/kofmut/Cli.kf --tag supervise-early` exits 0. Also run it 10 times on the original and 10 times on the fixed `supervise`, under the milestone 1 contention with `nice -n 10`. Record the exit statuses seen.

### 3. Fix `scripts/supervise`

In `scripts/supervise`:

- Rewrite the wait between TERM and KILL (the window for JVM shutdown hooks) without command substitution:

  ```bash
  local deadline=$(( ${EPOCHREALTIME//[!0-9]/} + 2000000 ))
  while (( ${EPOCHREALTIME//[!0-9]/} < deadline )); do ... ; done
  ```

  Keep its current condition (group or leader alive).
- After `wait "$KOF_MUT_CHILD"`, add a bounded 2 s wait until `kill -0 -- "-$KOF_MUT_GROUP"` and `kill -0 -- "-$KOF_MUT_CHILD"` both fail, as in `install.sh` `await_killed_group_exit`.
  - If the two functions end up identical apart from the condition, share one function with a parameter. Do not duplicate it.
  - Keep a short comment on each pitfall, as `install.sh` does.
- Confirm nothing else on the trap path runs `$(...)`. Today `cleanup`, `signal_child_before_and_after_setsid` and `interrupted` have none; keep it that way.

Acceptance:

- the mock's full fix variant from milestone 1, run on the edited file itself (not a hand copy), gives 0 exits 139 and 0 live members in both windows;
- `supervise-early` passes;
- by hand, under `LC_ALL=en_DK.utf8` and under `C.UTF-8`, a cleanup whose session stays alive returns after about 2 s per wait, not instantly and not unbounded. Record the measured milliseconds;
- these focused tags exit 0:
  - `kof test src/test/kof/kofmut/Cli.kf --tag check-observer`;
  - `kof test src/test/kof/kofmut/Cli.kf --tag startup-optimization` (INT/TERM after an emitted candidate);
  - the existing TERM forwarding test, through its queue tag or a temporary local run.

### 4. Diagnose the two load sensitive tests without changing bounds

Evidence only; keep every condition and bound exactly as it is.

- `Run.kf:1850`: replace `assert(report.durationMs < 5500)` with `runAssertEvidence(report.durationMs < 5500, ...)`, same condition. The evidence must give `durationMs`, `startedAt`, and the epoch ms of each `ready-<i>-test` file, so the next failure prints the timeline above without opening files.
- Give that test the extra tag `cleanup-deadline`, so it can run alone.
- `Cli.kf:1127`: on failure of `first`, print the content of every `timings.tsv` under the evidence directory named in stderr. A helper that finds `execution/*/timings.tsv` below `.agent/tmp/m6` of the project is enough. Keep the existing assertions.
- **Measure** under the milestone 1 contention, applied to the test process with `nice -n 10`, with `env --default-signal=INT,QUIT`:
  - `kof test src/test/kof/kofmut/Run.kf --tag cleanup-deadline`, 20 times;
  - `kof test src/test/kof/kofmut/Cli.kf --tag compatibility-limits`, 10 times.
  - Record pass/fail counts, the bounded case `durationMs` of each run (minimum, median, maximum), and the trial `durationMs` values printed by the Cli test.
  - Time cap: about 2 hours.
- **Report, do not change:**
  - for each test, state whether the failure reproduced and the measured margin to its bound;
  - list the options with their consequences: keep as is; change the test scenario (for example a smaller `KOF_MUT_TEST_COMMAND_DELAY`, which must still keep the trial above the old 8500 ms budget); change a product limit (a documented contract).
  - The user decides in a later branch.

Acceptance:

- a temporary local fault shows the new evidence, then is reverted. For example, run the bounded case with the condition copied as `durationMs < 1` in a scratch copy, or point the Cli helper at the retained evidence directory. Record both outputs in Progress;
- both focused tags pass after the revert;
- Progress has the measurement table and the options.

### 5. Notes and final validation

- `.agent/README.md`, "Two bash pitfalls in signal cleanup": remove "`scripts/supervise` still has the pattern … and is not fixed yet". Say both scripts now time cleanup with `EPOCHREALTIME` and wait for the killed group.
- Add one bullet to "Things that are easy to get wrong" only if milestone 4 found something a maintainer would otherwise misread. Example: "the slow compilation test's internal trial runs within 10 s per command, and extra load can push the trial's `kof test` past it; a failure says `compatibility killed verification failed`, not a compile timeout".
- `docs/cli.md` and `docs/cli.pt_BR.md` change only if the observable contract changed. It should not: 130/143 on INT/TERM is already promised at `docs/cli.md:155` and `:181`.
- Run the final validation below.
- As the last commit of the branch, remove this ExecPlan (`.agent/README.md`, "Records and history"), after moving anything worth keeping into the README or the PR description.

## Decisions

- **The test part delivers evidence and measurements, not fixes.** The user asked to diagnose before changing and not to loosen deadlines. The planning evidence points at documented limits (10 s probe command, 2 s cleanup plus a 1 s margin), and changing those is a product decision. Consequence: the branch can merge with the `supervise` fix even if the tests stay load sensitive, and a later branch takes the user's decision.
- **`supervise` gets the post KILL group wait even if the mock does not reproduce live members.** This mirrors `install.sh` (PR #11, kept as preventive by user decision on 2026-12-05). It is bounded to 2 s, so a cleanup can now take up to about 4 s in the worst case (2 s shutdown hook window plus 2 s after KILL). If milestone 1 shows the original never leaves live members, the PR must say the wait is preventive.

## Risks

- A killed member that becomes a zombie and is never reaped keeps `kill -0` true. The wait then lasts its full 2 s. The bound keeps this harmless, but if the mock shows it, record it.
- Editing `supervise` changes the launcher identity, so every disposable project in the tests prepares again. The suite already does that per project; no timing bound depends on it. Watch the first focused run for surprises.
- Contention can trigger unrelated readiness bounds, as batch m4 of PR #11 did. A failure that is not about these tests is noise: record it and move on. Do not chase it in this branch.

## Progress

Branch `fix/supervise-signal-cleanup`. Harness, raw results and `summary.txt`: `~/.local/state/kof-mut-dev/supervise-mock/` (`measure.sh`, `run-one.sh`, `all.sh`, `contend.sh`, `repeat-tests.sh`, `bin/setsid`, `results/`). The planning evidence (`check-d302eb74…`, the m6 evidence and `four-active-8168632923223285437`) was copied to `~/.local/state/kof-mut-dev/evidence-2026-12-04/` before it expires.

- [x] Milestone 1: mock measurements. 8 workers and 4 busy loops on CPUs 0 to 3, workers under `nice -n 10` and `env --default-signal=INT,QUIT`, memory below 70%. INT and TERM alternate; "live" counts runs with a non zombie member in the child's session right after supervise returns. In the `ready` window the fake child leads its session and has a member that ignores TERM plus a `sleep`.

  | Variant | Window | Runs | 130 | 143 | 139 | Live after return |
  | --- | --- | --- | --- | --- | --- | --- |
  | original (`e150efa`) | setsid | 800 | 218 | 231 | 351 | 0 |
  | original (`e150efa`) | ready | 800 | 29 | 25 | 746 | 738 |
  | timing only | setsid | 800 | 400 | 400 | 0 | 0 |
  | timing only | ready | 800 | 400 | 400 | 0 | 0 |
  | full fix (edited `scripts/supervise` itself) | setsid | 800 | 400 | 400 | 0 | 0 |
  | full fix (edited `scripts/supervise` itself) | ready | 800 | 400 | 400 | 0 | 0 |

  The crash is reproduced and the fix is proven for it. The live members of the original come from the crash itself: the trap dies before `KILL`, so a member that ignores TERM survives. The mock never showed a member still exiting after `KILL` in the timing only variant, so the post KILL group wait remains preventive (as in `install.sh`). Without contention the original returned 130/143 in 8 of 8 runs.
- [x] Milestone 2: test "early INT and TERM through the public launcher stop a child before or after setsid" (tags `supervise-early`, `check-cli-b`; `cli-b` took 809 s against 818 s for `cli-a` in the last check). Both windows are covered through public inputs: `setsid` with `src/test/fixtures/install-setsid`, `ready` with the new `src/test/fixtures/setsid-then-block`, which runs the real `setsid` and then blocks, so supervise waits in its `read -t` loop while the child leads its new session (checked: the child PID is preserved and is the session ID). A temporary fault (TERM status 144) failed the test with exit, child state and the `ps --sid` table, then was reverted. Under contention (`contend.sh`, see the deviation below): original 10 of 10 pass, fixed 10 of 10 pass. As expected, the test guards the exit status and session contract; the mock is the proof of the fix.
- [x] Milestone 3: `scripts/supervise` uses one `await_child_exit` for both waits (target the child for the shutdown hook window, its group after `KILL` and `wait`), with the two pitfall comments; no `$(...)` remains on the trap path. Bound measured by calling the function from the edited file against a live target: `en_DK.utf8` (`EPOCHREALTIME` printed `1796492161,162450`) 2011 and 2022 ms; `C.UTF-8` 2019 and 2022 ms. Focused tags exit 0: `supervise-early`, `check-observer` (2 tests), `startup-optimization` (9 tests), and the TERM forwarding test through a temporary local tag, removed afterwards. Note: the first `cleanup-deadline` run after editing supervise failed with `readiness missing: …/ready-0-test` while the mock loaded the machine and the launcher prepared again; the next runs passed.
- [x] Milestone 4: `Run.kf` now uses `runAssertEvidence(report.durationMs < 5500, cleanupTimeline(log, report))` and the test has tag `cleanup-deadline`; `Cli.kf` prints every `execution/*/timings.tsv` under the project's `.agent/tmp/m6` when `first` fails. Fault outputs, both reverted:
  - `durationMs < 1`: `durationMs=4713; startedAt=2026-12-05T17:47:21.692089099Z (1796492841692 ms); ready-0-test=1796492842050 ms (+358); ready-1-test=1796492842051 ms (+359); ready-2-test=1796492842052 ms (+360); ready-3-test=1796492842051 ms (+359)`.
  - `first.exitCode == 99`: printed `internal trial timings under …/.agent/tmp/m6:` followed by each `timings.tsv` path and content (for example `baseline 0 0 1771 52 2771 62 4661` and `0 0 0 0 1767 24 3162 37 0 4993`).

  Measurements, with the fixed supervise:

  | Test | Runs | Pass | Measured | Bound | Smallest margin |
  | --- | --- | --- | --- | --- | --- |
  | `Run.kf --tag cleanup-deadline`, bounded case `durationMs` | 20 | 20 | min 4734, median 4879, max 5047 ms | `< 5500` | 453 ms |
  | `Cli.kf --tag compatibility-limits`, trial `durationMs` (2 per run) | 10 | 10 | 12317 to 18391 ms | `> 8500` and `< 25000` | 3817 ms above 8500, 6609 ms below 25000 |

  Neither failure reproduced. On 2026-12-04, inside a full check with extra load, the margins were −65 ms and −2 ms (`testMs=10002` against the 10000 ms command limit).

  Deviation: the plan's contention (test pinned to 4 CPUs with 4 busy loops, `nice -n 10`) starves the test JVMs before they reach either bound: 4 of 4 runs of each test failed at `bootstrap compilation command exceeded 30000 ms` or at Run readiness (`results/heavy-4cpu-*`). The measurements above use 8 CPUs with 4 busy loops on the same CPUs and `nice -n 10` (`contend.sh 4-11 …`), which slowed `supervise-early` from 11 s to 17 s. That load is lighter than a full check plus extra load, which is why neither failure reproduced.

  Options for the user (not applied):
  - keep as is: both tests pass under single test load; a full check with extra load can still fail them, now with the timeline or the trial timings printed;
  - change the scenario: a smaller `KOF_MUT_TEST_COMMAND_DELAY` (for example 1.0 instead of 1.5) gives the trial's `kof test` more of its 10 s while the trial must still exceed 8500 ms; for the Run test this work did not evaluate a scenario change;
  - change a product limit: the 10 s per command of the compatibility probe (`docs/cli.md:181`) or the margin above the 2 s cleanup deadline (5500 ms in `Run.kf`); both are documented contracts.
- [x] Milestone 5: README updated (pitfall note and a bullet about the slow compilation test's misleading message); `docs/cli.md` and `docs/cli.pt_BR.md` unchanged because 130/143 (`:155`), the 10 s and 25 s probe limits (`:181`) and the 2 s cleanup deadline (`:153`) are unchanged. Final `./scripts/check` (2026-12-05, no IDE open): exit 0; version 1 s, contracts 12 s, cli-a 805 s, cli-b 826 s, run-b 854 s, run-a 966 s, install-c 997 s, install-b 1004 s, install-a 1116 s; 141 PASS lines, no FAIL, coverage guard silent; `supervise-early`, `cleanup-deadline` and `compatibility-limits` tests passed inside it. This plan is removed in the branch's last commit.

Unverified: none of the acceptance criteria. Remaining risk: a cleanup can now take up to about 4 s (2 s shutdown hook window plus 2 s after `KILL`) when a killed member lingers; the mock never hit the second wait's full bound.

## Validation

Focused, with the environment above:

```bash
kof test src/test/kof/kofmut/Cli.kf --tag supervise-early
kof test src/test/kof/kofmut/Cli.kf --tag compatibility-limits
kof test src/test/kof/kofmut/Cli.kf --tag startup-optimization
kof test src/test/kof/kofmut/Cli.kf --tag check-observer
kof test src/test/kof/kofmut/Run.kf --tag cleanup-deadline
```

Each must exit 0.

Final, with the IDE and other agent sessions closed (about 17 to 19 minutes):

```bash
PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

It must exit 0 with every queue at `exit 0`; record the per queue durations in Progress.

Before delivery:

- Check each acceptance criterion of every milestone separately, against its cited source: `docs/cli.md:153`, `:155` and `:181`; `install.sh:17`; the planning observations above. Record the command, the observed result and where the evidence is. A green check alone does not establish any of them.
- List any criterion left unverified, for example the `ready` window if no deterministic fixture exists. Do not present it as satisfied.
- In the PR description, state the honest status: proven fix, or preventive fix with the mock numbers.
