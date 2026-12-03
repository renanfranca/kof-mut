# Keep `.agent/tmp/` from growing

## Purpose and success

`.agent/tmp/` is the checkout's ignored scratch directory. On 2026-12-03 it held 4.7 GB after about six full checks:

| What | Size | Created by | Why it stays |
| --- | ---: | --- | --- |
| `install/journey-*` (186 directories) | 4.4 GB | `installJourney()`, `src/test/kof/kofmut/Install.kf:79`, used by 26 tests | No test removes its journey; some remove only the checkout copy |
| six of those journeys | 549 MB each | test `uninstall cannot cross the handoff before the application acquires its JVM lease` (`Install.kf`, about line 1310) | It copies the whole Kof distribution, embedded JDK included, into `<journey>/handoff Kof` (`cp -a --reflink=auto`, a full copy on ext4) and never removes it |
| `run-*`, `m3f/`, `m6/`, `check-*` and others | about 330 MB | KofMut in source mode (command logs, documented in `docs/cli.md`, "Reports and logs"), tests that keep diagnosis copies, `scripts/check` | Nothing ever removes them; about 25 MB per check |

The user removed everything except `.agent/tmp/perf/` by hand on 2026-12-03. The user decided on a simple policy:
- install tests remove their own journeys;
- every check first removes scratch entries older than 7 days;
- measurements keep their own command logs, so the 7 day rule cannot remove them.

Success, observable from outside:

1. An install test that passes leaves no new `.agent/tmp/install/journey-*` directory. One that fails keeps its journey as evidence.
2. The handoff test never leaves a copy of the Kof distribution, whether it passes or fails.
3. At its start, `./scripts/check` removes every scratch entry older than 7 days and nothing newer, and never touches `.agent/tmp/perf/`. This is safe with other runs in parallel, because nothing still running is 7 days old.
4. `scripts/measure-run` keeps each run's command logs inside that run's evidence directory under `perf/`, and leaves no `run-*` behind.

Product behavior does not change: source mode still writes `run-*` under the checkout, and `docs/` stays as it is.

## Context and limits

Read before starting:

- `AGENTS.md`, and `.agent/README.md` for how to validate with a compatible Kof first on PATH. KofMut refuses Kof 0.8.x; check the active version with `kof version`.
- `src/test/kof/kofmut/Install.kf`: `installJourney()`, `installJavaJourney()`, `startupJourney()` and their callers, and the handoff test. Several tests make directories read only with `chmod -R a-w` (for example about lines 165, 1064, 1214, 1238); restore write permission before removing a journey.
- `scripts/check`: it creates `.agent/tmp/check-<uuid>/` and runs the queues.
- `src/test/kof/kofmut/Cli.kf`, about lines 1170 to 1215: tests that run a script from `scripts/` on a disposable directory. They are the model for testing the new script.
- `scripts/measure-run`, lines 196 to 265: it copies `report.json`, `states.tsv` and `timings.tsv` into `<out>/budget-<budgetMs>-run-<n>-<runId>/`, and finds the run's log directory from the first mutant's `evidence` (`runLogs` in `environment.tsv`).
- Kof's `~/projects/kof/docs/stdlib/IO.md`, `Directory` section: `Directory(x).delete()` removes a directory recursively and returns `Bool`.

Limits:

- Do not change `src/main/`, `scripts/launch` or `docs/`.
- Never remove anything under `.agent/tmp/perf/`.
- Remove a journey only after the test's last assertion has passed, never in a `finally`, so a failing test keeps its evidence. The only `finally` removal is the distribution copy in the handoff test.

Safety boundary: This task is limited to authorized, defensive maintenance of this repository. Do not provide offensive guidance or policy-bypassing instructions.

## Milestones

### Milestone 1: install journeys clean up after themselves

Behavior, with examples:

- `kof test src/test/kof/kofmut/Install.kf --tag check-install-a` passes, and `ls .agent/tmp/install` lists the same entries before and after.
- With a temporary failing assertion at the end of one journey test (reverted afterwards): that test's journey stays, and the others of the same run are removed.
- In the handoff test, `<journey>/handoff Kof` does not exist after the test, whether it passed or failed. Prove the failure case with a temporary failing assertion placed after the copy, then revert it.

Edits in `src/test/kof/kofmut/Install.kf`:

- One named function that removes a journey: it restores write permission on the whole journey (`chmod -R u+w`), removes it with `Directory(base).delete()` and asserts the result. Call it as the last statement of every test that creates a journey, after its process cleanup and last assertion.
- In the handoff test, remove the distribution copy in a `finally` that wraps everything after the copy.

Validation:

- The three examples above, with the observed `ls` output and the temporary assertions recorded in the pull request description. Revert every temporary assertion; `git diff` then shows only the intended edits.
- `kof test src/test/kof/kofmut/Install.kf --tag check-install-a`, `--tag check-install-b` and `--tag check-install-c`: each `0 failed`.

### Milestone 2: a check removes scratch older than 7 days

Behavior, with examples. `.agent/tmp/` holds `run-old/` (modified 8 days ago), `run-new/` (1 day ago), `install/journey-old/` (8 days), `install/journey-new/` (1 day), `perf/data-old/` (30 days) and `notes-old.txt` (8 days).

- After the prune: `run-new/`, `install/`, `install/journey-new/` and `perf/data-old/` remain; `run-old/`, `install/journey-old/` and `notes-old.txt` are gone.
- An entry modified 6 days and 23 hours ago stays; one modified 7 days and 1 hour ago is removed. Use minutes (`-mmin +10080`), not `-mtime +7`, which would mean 8 days.
- Container directories are judged by their children, because adding a child refreshes the container's own time. The containers are `install/`, `m3/`, `m3f/` and `m6/`; the container itself is kept.
- A read only old entry is removed too.
- A missing `.agent/tmp/` is not an error.

Design: a small script, for example `scripts/prune-scratch <directory> <days>`, called by `scripts/check` with `.agent/tmp` and `7` before it creates `check-<uuid>/`. It can also be run by hand. The exact name is the executor's choice; the behavior above is the contract.

Tests first, in `src/test/kof/kofmut/Cli.kf`, tagged with exactly one of `check-cli-a` or `check-cli-b` so the coverage guard counts them. They build the example tree in a disposable temporary directory, age entries with `touch -d`, run the script and assert what remains. They never touch the real `.agent/tmp/`. Each new test must fail before the script exists, for that reason, and pass afterwards.

Validation:

- `bash -n` on `scripts/check` and the new script exits 0.
- `kof test src/test/kof/kofmut/Cli.kf --tag check-cli-a` and `--tag check-cli-b`: `0 failed`.

### Milestone 3: measurements keep their own command logs

Behavior: after `scripts/measure-run`, each `<out>/budget-<budgetMs>-run-<n>-<runId>/` contains `command-logs/` with the run's command logs and `timings.tsv`, and the original `run-<runId>-<suffix>/` no longer exists under the launcher root's `.agent/tmp/`. `environment.tsv` records the original path and the new location.

Edit in `scripts/measure-run`: after finding the run's log directory, move it (`mv`) to `<evidence>/command-logs`. Keep copying `timings.tsv` to `<evidence>/timings.tsv`. If the log directory cannot be found, keep today's message and do not fail the run.

Validation, on a fixture:

```bash
MEASURE_MAX_LOAD=64 scripts/measure-run bin/kof-mut fixtures/detected fixtures/detected/kof-mut.json fixtures/detected/scope.json 0 1 .agent/tmp/perf/measure-run-check
```

Then:
- `ls .agent/tmp/perf/measure-run-check/budget-0-run-1-*/command-logs/` shows the command logs and `timings.tsv`;
- no new `run-*` remains directly under `.agent/tmp/`;
- `git status --porcelain` shows nothing inside `fixtures/`.

Remove `.agent/tmp/perf/measure-run-check/` afterwards.

### Milestone 4: notes

- `.agent/README.md`, section "Validate": one sentence saying that each check first removes scratch older than 7 days (outside `perf/`), and naming the script for manual use.
- `.agent/performance.md`, section "How to measure": `measure-run` keeps each run's command logs in `command-logs/`.

## Progress

- [x] Milestone 1: install journeys clean up after themselves. 31 tests (not 26) create a journey; all three install queues pass and leave `.agent/tmp/install` empty; both temporary failure proofs observed and reverted.
- [x] Milestone 2: a check removes scratch older than 7 days. `scripts/prune-scratch`; tests age entries with `touch -d @<epoch>` because this machine's uutils `touch` reads `'6 days 23 hours ago'` as a future date.
- [x] Milestone 3: measurements keep their own command logs. Fixture run verified; the run's log directory is moved only when its name is `run-<runId>-*`.
- [x] Milestone 4: notes.
- [x] Final validation: `./scripts/check` exit 0 with every queue green and the coverage guard silent; `.agent/tmp/install` 4.0K; no `handoff Kof`. This plan is removed in the last commit, as `AGENTS.md` requires.

## Validation

Final validation, all must pass before the commit. Use the Kof setup from `.agent/README.md`.

1. `./scripts/check` exits 0, every queue is green and the coverage guard passes.
2. Right after it, `du -sh .agent/tmp/install` is a few MB at most (journeys from this check are gone), and `find .agent/tmp -path '*/handoff Kof'` prints nothing.
3. The examples and temporary failure proofs of Milestones 1 and 3 are recorded in the pull request description with their observed results.
4. `git diff --check` is clean, and `git status --porcelain` shows only:
   - `src/test/kof/kofmut/Install.kf`;
   - `src/test/kof/kofmut/Cli.kf`;
   - `scripts/check` and the new script;
   - `scripts/measure-run`;
   - `.agent/README.md` and `.agent/performance.md`;
   - this plan, which the last commit removes.

Executor obligations before delivery:

- For each criterion, recheck that the expectation matches its source (this plan's examples and the scripts it names), separately from whether the run shows it.
- Record the command, the observed result and the evidence for each criterion in the pull request description, not in a new file under `.agent/`. A green check alone does not establish the failing test or handoff examples.
- List failed checks and unverified criteria explicitly before delivery.
