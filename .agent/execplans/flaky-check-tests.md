# Diagnose and fix the two load-sensitive check failures

## Purpose and success

`./scripts/check` takes about 25 minutes, and on 2026-12-03 two back-to-back runs each failed one different test under heavy load (load1 above 40), with no related code change. A random failure costs another full check to confirm, so every validation in this repository gets more expensive. After this work:

- each of the two tests either has a confirmed root cause fixed without loosening what it asserts, or is recorded as not reproduced with the evidence gathered and the attempts made;
- whenever either test fails again, its own output names the cause (exit code, stderr, process states), so a single failure is enough to diagnose it.

The two failures, observed on 2026-12-03 with Kof 0.7.0 first on PATH, `KOF_MUT_COMPATIBILITY_OTHER` set to 0.6.4, `LC_ALL=C.UTF-8`, power profile `balanced`:

1. `src/test/kof/kofmut/Run.kf:703`, "check counters are validated before narrowing on baseline and variants" (queue `check-run-a`, tag `counters`), on commit `9cd7b82`. Output: `one report path announcement required: ` with nothing after the colon, then `behavior failed; see evidence above`. `reportPath` (`Run.kf:847`) prints only stdout, so the exit code and stderr of the failing `./bin/kof-mut run` are unknown, and so are the stage and the counter value of the loop iteration.
2. `src/test/kof/kofmut/Install.kf:432`, "INT and TERM stop installer children before and after emission and permit recovery" (queue `check-install-a`, tag `update`), on commit `cfd0b78`. Output: `installer children remain active after interruption` (assertion at `Install.kf:468`). The failing stage (`before`/`after`) and signal (`INT`/`TERM`) and which processes remained are unknown.

Neither test changed between `cfd0b78` and `9cd7b82`, and each passed in the other run.

## Context and limits

- Validation setup used everywhere below (see `.agent/README.md`, "Kof compatibility"):

  ```bash
  export PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
         KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
         LC_ALL=C.UTF-8
  ```

  `kof version` must print `kof 0.7.0`. KofMut refuses Kof 0.8.x.
- Kof `assert` messages must be literals; dynamic evidence goes through `runAssertEvidence` (`Run.kf:2154`) and `installAssertEvidence` (`Install.kf:1339`), which print the evidence and then fail.
- Kof has no test name filter; select by tag. `counters` selects only the Run test. `update` selects 9 Install tests, including this one.
- `/usr/bin/mkdir` is uutils; use `flock` for mutual exclusion in fixtures (`.agent/README.md`).
- Do not loosen any assertion, add retries around the failing command, or raise any timeout to make a test pass. Do not touch the cleanup timing bounds described in `.agent/README.md`.
- A change to a product limit or a documented contract (for example the `timeout ... 10` calls in `scripts/launch`, or the 90 s preparation deadline in `docs/cli.md:181`) is a decision for the user: stop and ask before making it.

Leading hypotheses, read from the code during planning; they are not confirmed:

- **Run test.** An empty stdout means `./bin/kof-mut` exited before the engine announced a report. `scripts/launch` bounds several preparation steps at 10 s (`scripts/launch:38` `kof info --json`, `:59` `sha256sum`, and others) and fails with exit 2 and a message on stderr only. Under load1 of 30 to 40 a JVM start for `kof info --json` can plausibly exceed 10 s. Waiting on the preparation lock held by the concurrent `check-run-b` queue is another candidate.
- **Install test.** `install.sh` `cleanup` (lines 17 to 24) sends TERM and KILL to the child's group, but waits only for the group leader (`wait "$KOF_MUT_CHILD"`). Other members of the group, such as the compiler JVM and the controlled toolchain script (`src/test/fixtures/controlled-toolchain/kof:27`), can still be exiting when the installer returns, and `installProcessGroupActive` (`Install.kf:73`) counts every non-zombie member of the session. `docs/cli.md:62` promises "INT/TERM stop installer children and return 130/143", which reads as stopped before the return. `scripts/supervise` and the run cleanup (`docs/cli.md:153`) already wait for the group with a 2 s deadline.

## Milestones

### 1. Failure output names the cause

Edits:

- `src/test/kof/kofmut/Run.kf`, counters test: before calling `reportPath(result.stdout)` in the loop, assert through `runAssertEvidence` that stdout contains `reportPath=`, with evidence `stage`, `value.field`, `value.value`, `result.exitCode`, stdout and stderr. Do the same for the `boundary` run after the loop. Keep every existing assertion.
- `src/test/kof/kofmut/Install.kf`, INT/TERM test: replace the literal assertion at line 468 with `installAssertEvidence(!installProcessGroupActive(group), ...)` whose evidence contains `stage`, `signal`, `group`, and the output of `/bin/ps -o pid,ppid,pgid,sid,stat,etime,args --sid <group>` taken at that moment. Keep the same condition.

Acceptance, with planned verification:

- With a temporary local fault (for example running the counters test with a PATH where `kof` resolves to a script that exits 1), the counters test fails and its output shows the stage, the counter field and value, a nonzero exit code and the launcher's stderr line `kof-mut: ...`. Revert the fault and record the observed output in Progress.
- With a temporary local fault (for example, checking `installProcessGroupActive(group)` once before the `kill` call with the new evidence assertion expecting it inactive), the Install test prints stage, signal, group and a `ps` table with the compiler process. Revert the fault and record the output.
- After reverting, `kof test src/test/kof/kofmut/Run.kf --tag counters` and `kof test src/test/kof/kofmut/Install.kf --tag update` pass.

### 2. Reproduce under constrained CPU

Run each focused tag repeatedly with CPU contention and keep every output, for example in `$CLAUDE_JOB_DIR/tmp` or another directory outside the checkout:

```bash
for i in $(seq 1 10); do
  taskset -c 0-3 kof test src/test/kof/kofmut/Run.kf --tag counters > counters-$i.out 2>&1; echo "counters $i exit $?"
done
```

and the same with `Install.kf --tag update`. If 10 attempts do not reproduce, add contention: run 3 copies of the focused tag at the same time on the same CPU set, or fewer CPUs (`taskset -c 0-1`). Record the contention used, the attempts, and the failure rate. Cap this milestone at about 2 hours of machine time.

Acceptance: for each test, Progress records either at least one reproduction with the milestone 1 evidence and the root cause it shows, or "not reproduced" with the attempts and contention tried. A cause is confirmed only when the printed evidence shows it (for example a stderr naming `kof info --json failed`, or a `ps` row of a group member in state other than `Z` after the installer exit).

### 3. Fix the confirmed causes

Apply only what the evidence supports:

- **Install, if members of the installer group are still exiting when `install.sh` returns:** in `install.sh` `cleanup`, after the KILL, wait until the group has no live member (`kill -0 -- "-$KOF_MUT_GROUP"` failing, or no non-zombie in `/proc`), bounded by 2 s as in `scripts/supervise`, then return. The test keeps asserting immediately after the installer exits. This makes the documented promise true at return; if the wording of `docs/cli.md:62` needs adjusting, change `docs/cli.md` and `docs/cli.pt_BR.md` together.
- **Run, if the launcher fails a preparation limit under load:** stop and ask the user with the evidence (which step, the measured duration if available, the limit). Do not change the limit in this plan without that decision.
- **Any other confirmed cause:** fix it at its source with a test that shows it; if the fix changes a product contract, stop and ask.
- **Not reproduced:** keep the milestone 1 evidence and change nothing else.

Acceptance for a fix: under the same contention that reproduced the failure, the focused tag passes at least three times the number of attempts that the first reproduction took (at least 10), and Progress records the runs. For the Install fix, the evidence assertion still runs right after the installer exit, without polling in the test.

### 4. Notes and final validation

- If a root cause was confirmed, add one bullet to `.agent/README.md`, "Things that are easy to get wrong", with the cause and how to recognize it. If nothing was reproduced, add nothing there.
- Run the final validation below.
- As the last commit of the branch, remove this ExecPlan (`.agent/README.md`, "Records and history"), copying any finding worth keeping into the README bullet first.

## Progress

- [x] Milestone 1: evidence in both tests, fault injections observed and reverted (2026-12-04).
  - Counters fault (`kof` on PATH exiting 1): output `mutant: filesChecked=4294967297 exit=2`, empty stdout, stderr `kof-mut: kof info --json failed` and the evidence path.
  - Install fault (evidence assertion copied before the `kill`): output `stage=before signal=INT group=<pgid>` and a `ps` table with the `scripts/launch` leader, the bootstrap JVM, the `KofJvmMain` JVM and the controlled toolchain `kof build`.
  - Reverted; both focused tags exit 0.
- [x] Milestone 2: reproduction attempts recorded for both tests (2026-12-04, about 2 h of machine time).
  - Harness pitfall found first: a bash script that starts `kof test` or `./scripts/check` with `&` gives them SIGINT and SIGQUIT ignored (`SigIgn` 0x6), bash cannot trap a signal ignored at entry, and every INT/TERM test then fails (`installer did not terminate`, `wrong early cancellation exit: 143`, Run and Cli INT tests). All Install attempts made that way were discarded. Valid runs wrap each command in `env --default-signal=INT,QUIT`.
  - Counters: not reproduced in 32 attempts: 10 with `taskset -c 0-3`, 19 focused runs alongside full checks (load1 up to 41), 3 inside full checks.
  - Install INT/TERM: reproduced once in 7 valid attempts (1 focused alone, 3 inside full checks, 3 focused alongside full checks with load1 up to 41). Evidence: `stage=after signal=INT group=1168979` with an empty `ps` table taken a few milliseconds after the failing check, so a session member was non zombie at the check and gone right after.
  - Isolated experiment outside the checkout, copying the `install.sh` cleanup pattern (session leader plus a JVM child, TERM and KILL to the group, `wait` on the leader only, then `ps --sid`), with the session niced and pinned to one CPU shared with 4 busy loops: 4 of 10 runs showed members still in state `RN` after the `wait` (the JVM and `/bin/sleep 0.02`). With a 2 s bounded `kill -0 -- -group` wait added, 10 of 10 were clean, waits of 175 to 926 ms.
  - Side observations, not in scope: with the extra load, one full check also failed `slow compilation and mutation trials retain real behavioral approval` (compile exceeded its 30 s deadline) and `persistent cleanup failure shares one deadline across concurrent callers and cannot approve`.
- [x] Milestone 3: confirmed causes fixed, or decisions requested, or "not reproduced" recorded.
  - Counters: not reproduced; only the milestone 1 evidence stays.
  - Install: the evidence assertion now prints the same `ps` snapshot that decides the condition (`installSessionMembers`, `installMembersActive`), so a repeat shows the member row. `install.sh` `cleanup` now waits after the leader `wait` until `kill -0 -- -group` fails, bounded by 2 s (`await_killed_group_exit`), as `scripts/supervise` does. Not yet verified: the verification batch (full check in a loop, 4 focused fixed loops, counters loop, 2 focused loops on an unfixed copy) was stopped by Claude Code for low system memory before any attempt finished. Pending: 21 passes of the focused `update` tag under the reproducing contention, with fewer concurrent suites.
  - User decision (2026-12-04): verify with CPU busy loops instead of a looping check or the counters tag: 4 `while :; do :; done` pinned with `taskset` to the test CPUs, tests under `nice -n 10`, everything under `env --default-signal=INT,QUIT`; 2 focused `update` loops with the fix and 1 on an unfixed copy as control; stop above 70% memory. Pass: 21 fixed passes with no INT/TERM failure. If the control never fails, report before committing.
  - Batch m4 (CPUs 0-5): too heavy. The control's first run failed 5 of 9 tests on the 92 s readiness bound (`evaluation readiness missing after 91555 ms`), never reaching the INT/TERM assertion. Stopped after 25 min.
  - Batch m5 (CPUs 0-11, about 20 min per run, memory peak 58%): fixed 7 passes and 1 failure, control 4 passes. The failure was another test: "early INT and TERM cancel both unregistered children and children awaiting setsid" printed `wrong early cancellation exit: 139`, window `setsid`, signal TERM. Apport logged `signal 11` for the `bash` running that `install.sh` at the same time (and once more at 18:04 during m4); the log has no other crash since 2026-11-23.
  - Cause, confirmed with a mock outside the checkout (copies of `install.sh`, a fake `scripts/launch`, a fake `setsid` on PATH that blocks like `src/test/fixtures/install-setsid`, 8 parallel workers on 4 CPUs with 4 busy loops and `nice -n 10`): the first `await_killed_group_exit` used `$(date +%s%3N)` inside the EXIT trap; when INT/TERM interrupts the `read -r -t 0.1 -u8` readiness loop, bash 5.3.9 then segfaults. First fix: 371 of 800 and 474 of 1200 runs exited 139 in the blocked `setsid` window, 784 of 800 when the child had already called `setsid`; original `install.sh`: 0 of 2000. The same loop timed with `${EPOCHREALTIME/./}` and no command substitution: 0 of 2400 (with `/bin/sleep 0.02`, now in `install.sh`), and 0 of 1600 with `read -t` on the barrier FIFO. The mock never showed a live member after exit for the original, so it does not reproduce the original race.
  - Batch m6, same setup as m5, with the corrected `install.sh` (2026-12-04 20:37 to 2026-12-05 00:38, about 20 min per run, memory peak 60%): fixed 24 passes of 24 (criterion of 21 reached at 00:18), no INT/TERM failure, no exit 139, no apport crash. Control: 12 passes of 12, so this contention did not reproduce the original race; the run shows the fix causes no regression under load, not that it removes the race. Stopped for the user's decision before committing.
  - User decision (2026-12-05): keep the `install.sh` fix as preventive, not as proven against the original failure.
  - Locale fix: `EPOCHREALTIME` uses the locale's decimal separator. With `LC_ALL=en_DK.utf8` it printed `1796478798,929641`, and the previous `${EPOCHREALTIME/./}` deadline evaluated to `2929641` (the comma operator kept only micros + 2000000), so the 2 s bound silently disappeared. Now `${EPOCHREALTIME//[!0-9]/}`; checked by hand: under `en_DK.utf8` the deadline was `1796478800929641`, equal to seconds*1000000 + micros + 2000000, and the same under `C.UTF-8` and `en_US.UTF-8`. The real `await_killed_group_exit`, called on a session that stays alive, returned after 2009 ms under `en_DK.utf8` and 2023 ms under `C.UTF-8`.
- [x] Milestone 4: notes updated, final validation passed (2026-12-05).
  - `.agent/README.md`: background launch item and the two bash pitfalls (SIGSEGV after `$(...)` in the trap, `EPOCHREALTIME` locale), with `scripts/supervise` named as still having the first pattern. No separate root cause bullet for the install race, because the fix is preventive and not proven against the original failure.
  - Focused: `--tag update` `0 failed of 9` (529 s), `--tag counters` `0 failed of 1` (79 s).
  - Final `./scripts/check` with the IDE closed: exit 0 in 1123 s. Queues: version 0 s, contracts 1 s, cli-a 818 s, cli-b 809 s, run-a 972 s, run-b 864 s, install-a 1122 s, install-b 1010 s, install-c 1001 s.

## Validation

Focused, with the setup above:

```bash
kof test src/test/kof/kofmut/Run.kf --tag counters
kof test src/test/kof/kofmut/Install.kf --tag update
```

Both must exit 0.

Final, with the IDE and other agent sessions closed:

```bash
PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

It must exit 0, with every queue reporting `exit 0`. Record the per queue durations in Progress. Before delivery, check each acceptance item above separately and list any that is unverified; a green check alone does not establish them.
