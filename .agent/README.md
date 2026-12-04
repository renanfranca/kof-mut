# KofMut maintainer notes

Current state for maintainers and agents. Product documentation starts at [README](../README.md) ([Português](../README.pt_BR.md)); installed documentation does not depend on this directory. Rewrite this file when the state changes; do not append a log.

## Validate

`./scripts/check` is the validation entry point. It runs the test suites as parallel queues plus a coverage guard that fails when the queue tags do not cover every test of a file, and takes about 17 minutes. Each check first removes scratch entries under `.agent/tmp/` older than 7 days, never touching `perf/`; an entry it cannot remove is reported and does not stop the check; run `scripts/prune-scratch .agent/tmp 7` to do the same by hand. Focused runs: `kof test src/test/kof/kofmut/Run.kf --tag check-run-a` (or another queue tag).

## Kof compatibility

- KofMut refuses Kof 0.8.0 and later before any evaluation. Since Kof 0.8.0, `json.decode` into a record field typed `Object` or `List<Object>` throws `JSN006` when the payload has another shape, and `src/main/kof/kofmut/JsonShape.kf` decodes configuration and check output that way before validating it.
- Until that is fixed, run tests and measurements with a compatible Kof first on PATH. Check which one is active with `kof version`. The install tests also need a second compatible installation in `KOF_MUT_COMPATIBILITY_OTHER` and a UTF-8 locale, for example:

  ```bash
  PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
  KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
  LC_ALL=C.UTF-8 ./scripts/check
  ```

## Things that are easy to get wrong

- **Timing bounds in cleanup tests.** With a per command timeout, three cleanup tests measure from the blocked command's start (the fixture's `ready-<candidate>-test` file), not from the run's start, because startup and baseline take 1 to 2 s under the check's own load. The bound is `timeout + 3500` ms; a restarted 2000 ms cleanup deadline measured +3995 to +4206 ms, so the margin is about 500 ms. Do not loosen it.
- **`mkdir` is not a lock on this machine.** `/usr/bin/mkdir` is uutils coreutils, and two concurrent calls on the same path can both succeed. Test fixtures that need mutual exclusion use `flock`.
- **The installed `kof-mut` is a separate copy.** It changes only when `./install.sh` runs again. KofMut ignores unknown configuration keys, so an older installation silently ignores a newer key such as `fastJvmCommands`.

## Performance

See [performance.md](performance.md): where the time goes, measured results, the identity check and how to measure.

## Records and history

- Pending work is tracked outside this repository, not here.
- An ExecPlan lives in `.agent/execplans/` only while its branch is open; the pull request that completes the work removes it.
- Older plans, validation records and manifests are preserved in the tag `agent-records-2026-12`. List them with `git ls-tree -r --name-only agent-records-2026-12 .agent` and read one with `git show agent-records-2026-12:<path>`. The original root EXECPLAN is at `git show 6764595:EXECPLAN.md`.
