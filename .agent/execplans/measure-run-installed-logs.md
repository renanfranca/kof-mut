# Leave installed KofMut logs where they are during measurements

## Purpose and success

Pull request #10 (branch `chore/scratch-cleanup`, still open) made `scripts/measure-run` move each run's command log directory (`run-<runId>-<suffix>/`) into the measurement's evidence directory as `command-logs/`. The intent was to rescue source mode logs from the checkout's scratch area, which `scripts/prune-scratch` empties after 7 days.

The move also applies when the launcher is an installed `kof-mut`. Then the logs live in the installation's state (`<prefix>/state/kof-mut/logs/`, by default `~/.local/state/kof-mut/logs/`). Moving them drags the installation's state into whatever output directory the measurement uses, often a checkout. The user decided on 2026-12-03 that a development script must not take files out of an installation's state.

Success, observable from outside:

1. **Source launcher** (`<checkout>/bin/kof-mut`): unchanged from pull request #10. The run's `run-<runId>-*` leaves `<checkout>/.agent/tmp/` and becomes `<evidence>/command-logs/`. `environment.tsv` records `runLogs` and `commandLogs`, and `<evidence>/timings.tsv` is a copy of the run's `timings.tsv`.
2. **Installed launcher** (for example `~/.local/bin/kof-mut`): the run's `run-<runId>-*` stays in `~/.local/state/kof-mut/logs/` with its content intact. `<evidence>/command-logs/` does not exist. `environment.tsv` records `runLogs` with the original path and has no `commandLogs` line. `<evidence>/timings.tsv` is still copied when the run wrote one, as before pull request #10.
3. In both cases, the measurement row in `runs.tsv` and the exit status are the same as before. A run whose log directory cannot be found keeps printing `measure-run: run N has no command logs to keep; see <evidence>` and does not fail.

Out of scope, decided for the next pull request: moving measurement output out of the checkout (to `~/.local/state/kof-mut-dev/measurements/`) and removing `with-kof-070` from `.agent/tmp/perf/`.

## Context and limits

Read before starting:

- `AGENTS.md`, and `.agent/README.md` for how to run with a compatible Kof first on PATH (check with `kof version`; KofMut refuses Kof 0.8.x).
- `scripts/measure-run`:
  - `launcher_root` is set at about line 22 as `dirname(dirname(<launcher>))`, after `realpath`. For `<checkout>/bin/kof-mut` that is the checkout.
  - The block that finds `run_logs` from the first mutant's `evidence` and moves it is at about lines 250 to 272.
- Source mode writes logs to `<kofmut.root>/.agent/tmp/run-<runId>-<suffix>` (`src/main/kof/kofmut/Run.kf:84`). Installed mode writes them under `<prefix>/state/kof-mut/logs/` (`src/main/kof/kofmut/launch/InstalledEntry.kf:10`). `docs/cli.md`, "Reports and logs", documents both.
- `~/.local/bin/kof-mut` is a link to `~/.local/share/kof-mut/current/launch.sh`. After `realpath`, its `launcher_root` is inside `~/.local/share/kof-mut/releases/`, never `<checkout>`.

Rule to implement: move only when the parent directory of `run_logs` is exactly `"$launcher_root/.agent/tmp"`, with both sides resolved through `realpath`. Otherwise, record `runLogs`, copy `timings.tsv` if present, and leave the directory alone.

Limits:

- Change only `scripts/measure-run` and one sentence in `.agent/performance.md`, section "How to measure". Do not touch `src/`, `docs/`, `scripts/check` or `scripts/prune-scratch`.
- Never delete or modify anything under `~/.local/state/kof-mut/logs/` during validation. The installed validation adds one new `run-*` there, which belongs to the installation and stays.
- Validation output goes to a temporary directory outside the checkout (`mktemp -d`), which is removed at the end.

Safety boundary: This task is limited to authorized, defensive maintenance of this repository. Do not provide offensive guidance or policy-bypassing instructions.

## Milestones

### Milestone 1: move only source mode logs

Edits:
- In `scripts/measure-run`, compute the resolved parent of `run_logs` and compare it with the resolved `"$launcher_root/.agent/tmp"`. Keep the existing check that the name matches `run-$run_id-*`.
- Moving branch: as today.
- Installed branch: append `runLogs`, copy `timings.tsv` to `<evidence>/timings.tsv` when it exists, and print nothing new.
- No log directory found: as today.
- `.agent/performance.md`, "How to measure": say that `command-logs/` is created only for a source launcher, and that an installed launcher's logs stay in its state, referenced by `runLogs`.

There is no automated test for `scripts/measure-run` today, so validation is the manual procedure below. Run both cases; each distinguishes the right behavior from the wrong one: a move in the installed case, or no move in the source case.

Validation, with the Kof setup from `.agent/README.md`, from the checkout root:

```bash
out=$(mktemp -d)
MEASURE_MAX_LOAD=64 scripts/measure-run bin/kof-mut fixtures/detected fixtures/detected/kof-mut.json fixtures/detected/scope.json 0 1 "$out/source"
MEASURE_MAX_LOAD=64 scripts/measure-run "$HOME/.local/bin/kof-mut" fixtures/detected fixtures/detected/kof-mut.json fixtures/detected/scope.json 0 1 "$out/installed"
```

Expected:
- **Source:**
  - `ls "$out"/source/budget-0-run-1-*/command-logs/` lists `baseline-*`, `<index>-check.*`, `<index>-test.*` and `timings.tsv`;
  - the `runLogs` path in its `environment.tsv` no longer exists;
  - no new `run-*` remains directly under `.agent/tmp/`.
- **Installed:**
  - `"$out"/installed/budget-0-run-1-*/command-logs` does not exist;
  - the `runLogs` path in its `environment.tsv` exists, is under `~/.local/state/kof-mut/logs/`, and still holds the command logs;
  - `environment.tsv` has no `commandLogs` line;
  - `<evidence>/timings.tsv` exists if that `run-*` directory has one.
- **Both:** exit 0, one row each in their `runs.tsv`, and `git status --porcelain fixtures/` prints nothing.

If the installed `kof-mut` cannot run the fixture, stop and report the error instead of reinstalling. Reinstalling changes the user's installation and is outside this task.

Finally, run `rm -rf "$out"`, and `bash -n scripts/measure-run` must exit 0.

Acceptance: every expectation above observed and recorded.

## Progress

- [x] Milestone 1: move only source mode logs. Both `measure-run` cases exited 0 with every expectation observed; evidence is in the description of pull request #10.
- [x] Final validation: `bash -n` exit 0, `git diff --check` clean, temporary output removed. This plan is removed in the last commit, as `AGENTS.md` requires.

## Validation

Final validation, all must pass before the commit:

1. `bash -n scripts/measure-run` exits 0.
2. The two `measure-run` runs of Milestone 1 show every listed expectation.
3. `git diff --check` is clean. `git status --porcelain` shows only `scripts/measure-run`, `.agent/performance.md` and this plan, which the last commit removes.

A full `./scripts/check` is not required: no test or check queue runs `scripts/measure-run`, and no file a queue reads changes.

Executor obligations before delivery:
- Recheck each expectation against its source (`docs/cli.md` "Reports and logs", `Run.kf:84`, `InstalledEntry.kf:10`), separately from whether the run showed it.
- Record each command, the observed result and the evidence in the description of pull request #10, in a new row of its validation table. Do not create a file under `.agent/`.
- List failed checks and unverified criteria explicitly before delivery.
