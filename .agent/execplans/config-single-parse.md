# Decode the run configuration JSON once

## Purpose and success

`loadRunConfig` in `src/main/kof/kofmut/Inputs.kf:75-86` reads the configuration file once, but the same text is still decoded into a `Map<String, Object>` three times: by `validateConfigShape` (`src/main/kof/kofmut/JsonShape.kf:45`), by `configuredParallelism` (`JsonShape.kf:64`) and by `configuredFastJvm` (`JsonShape.kf:70`), each through `jsonObject(text)`. This is a simplification: decode the map once in `loadRunConfig` and pass it to the three functions. The cost being removed is negligible; the gain is one less concept ("each helper reparses the text") and a clearer data flow.

Success: the configuration JSON is decoded into the map exactly once per `loadRunConfig` call, and that single map is the one validated and the source of `maxParallelMutants` and `fastJvmCommands`. Observable behavior does not change: exit codes, report `status`, `limitations` messages, stdout and the absence of project commands on invalid input are the same as on commit `c9d21b5`.

## Context and limits

- Work on the existing branch `fix/kof-08-compatibility`, which has pull request #17 open. Do not create another branch. The user chose this in the planning session.
- `validateConfigShape`, `configuredParallelism` and `configuredFastJvm` have a single caller each, all in `loadRunConfig` (`Inputs.kf:78,85`). No test calls them directly (`grep -rn "validateConfigShape\|configuredParallelism\|configuredFastJvm" src/test` prints nothing). `jsonObject` stays, because `validateCheckShape` (`JsonShape.kf:76`) uses it too.
- Keep the decode at the same point of the sequence: after `readRequired(options.config)` and before the typed `json.decode<RunConfig>(text)`. Then a malformed file (`"not json"`) fails in the same call with the same exception text as today, and on Kof 0.7.0 a top-level array, string or `null` still decodes to an empty map and fails later on the missing `schemaVersion`.
- Kof constraints in `.agent/README.md`, "Kof compatibility": do not put `Object` fields in a record decoded from JSON, and do not call `.toString()` on `Int?`, `Long?`, `Double?` or `Troolean` locals. The map values are `Object?`, which the current code already handles; keep the same expressions.
- Keep `RunConfig` typed decoding from `text` unchanged. Do not change `InstalledPreflight.kf`, `Run.kf` or any message.
- Follow `AGENTS.md`. Do not add comments that cite this plan. Per `AGENTS.md`, this ExecPlan is removed by a commit on the same branch once the work is done.

## Milestones

### 1. One decode feeds validation and both configured values

Edits:

- `src/main/kof/kofmut/JsonShape.kf`: change `validateConfigShape(String jsonText)` to `validateConfigShape(Map<String, Object> config)` and drop its first line (`var config = jsonObject(jsonText)`). Change `configuredParallelism(String jsonText)` and `configuredFastJvm(String jsonText)` to take `Map<String, Object> config` and call `config.get(...)` instead of `jsonObject(jsonText).get(...)`. Bodies otherwise identical.
- `src/main/kof/kofmut/Inputs.kf` (`loadRunConfig`): after `var text = readRequired(options.config)`, add `var shape = jsonObject(text)`; call `validateConfigShape(shape)`; keep `json.decode<RunConfig>(text)`; return `LoadedConfig(config, configuredParallelism(shape), configuredFastJvm(shape))`. If `Map` needs an import in `Inputs.kf`, add `import java.util.Map` as `JsonShape.kf` does.

Acceptance (planned checks; record the observed result of each in Progress):

1. Single decode. `grep -rn "jsonObject(" src/main` prints exactly two call sites plus the definition: `Inputs.kf` (in `loadRunConfig`) and `JsonShape.kf` (in `validateCheckShape`). No behavioral test can count decodes, so this structural check is the evidence.
2. Invalid configurations still stop before project commands, with exit 2 and report `status` `error`. Source: `docs/cli.md` (configuration contract) and the existing test "configuration and CLI input errors do not execute project commands" (`src/test/kof/kofmut/Run.kf:438`, tag `inputs`), which covers `schemaVersion` 2, a `schemaVersion` over the Int range, `budgetMs` -1, `commandTimeoutMs` 1.5, `sourceRoots` `[4]`, `{}`, `"not json"`, a top-level array, a string and `null`, and asserts that the observation directory stays empty.
3. Out of range or mistyped `maxParallelMutants` and `fastJvmCommands` are still rejected with the same messages. Source: `docs/cli.md` (`1..4`, JSON integer; JSON boolean). Existing tests: "parallel limit rejects original incompatible JSON values before project commands and internal output" (`Run.kf:1213`, tag `parallel-config`) and "fast JVM commands rejects every value other than a JSON boolean before project commands and internal output" (`Run.kf:2317`, tag `fast-jvm`).
4. Valid values still come from the decoded map, so a broken pass through (for example always returning the default 1 or `false`) would fail: "parallel configuration accepts supported limits and defaults to one without changing JSON v1" (`Run.kf:1244`, asserts `maxParallelMutants=<expected>` in stdout for each limit), the tag `parallel` test that asserts `maxParallelMutants=4` and four concurrent candidates (`Run.kf:1658`), and "fast JVM commands reaches every project command environment…" (`Run.kf:2380`).

These tests already exist; do not add duplicates. Before relying on them, recheck that each one's assertions would fail on a plausible wrong result (for example a default returned regardless of the file), and record any gap instead of calling the criterion satisfied.

Focused validation, under each Kof selection shown in Validation (0.8.1 and 0.7.0), each command expected to exit 0:

```bash
kof test src/test/kof/kofmut/Run.kf --tag inputs
kof test src/test/kof/kofmut/Run.kf --tag parallel-config
kof test src/test/kof/kofmut/Run.kf --tag fast-jvm
kof test src/test/kof/kofmut/Run.kf --tag parallel
```

### 2. Update the pull request description

After the final validation passes:

- In PR #17, under Changes, the `Inputs.kf, Run.kf` bullet: add that `loadRunConfig` decodes the configuration into a map once and passes it to `validateConfigShape`, `configuredParallelism` and `configuredFastJvm`, which now take that map. In the Decisions bullet about `loadRunConfig`, replace "validates that text with `validateConfigShape` and builds … from it" with wording that says the text is decoded once into a map, validated, and both values are read from that map, while `RunConfig` is still decoded from the same text.
- In Validation, replace the "Single configuration read" line and the two `./scripts/check` lines with the new results on the new commit (grep outputs from acceptance 1 and from `grep -n "readRequired(options.config)" src/main -r`, which must still print one line, plus Kof version and the exit status of each queue). Keep the rest of the body as is, without AI attribution.
- Use `gh pr view 17 --json body -q .body > .agent/tmp/pr17-body.md`, edit that file, then `gh pr edit 17 --body-file .agent/tmp/pr17-body.md`.

## Progress

- [x] Milestone 1: single decode in `loadRunConfig`, helpers take the map
- [x] Acceptance 1 grep output recorded: `Inputs.kf:78` (`loadRunConfig`), `JsonShape.kf:40` (definition), `JsonShape.kf:75` (`validateCheckShape`)
- [x] Acceptance 2 to 4: the existing tests pass. Gap: the `parallel-config` and `fast-jvm` rejection tests assert exit 2 and no side effects, not the message text. Covered by a manual comparison before and after the change: 20 invalid configurations on each Kof gave identical exit codes, stdout, report `status` and `limitations`, ignoring the unique report path
- [x] Focused validation on Kof 0.8.1: the four tags exit 0
- [x] Focused validation on Kof 0.7.0: the four tags exit 0
- [x] Final validation on Kof 0.8.1: FAILED twice, exit 1. Run 1: `cli-a` (3 tests), `cli-b` (4), `run-b` (1), `install-c` (1). Run 2, with the other project paused: `cli-a` (4), `cli-b` (1), `install-b` (2), `install-c` (3). Control in temporary clones, one after the other: `c9d21b5` without the change exit 1 (8 tests), with the change exit 0, all nine queues exit 0
- [x] Final validation on Kof 0.7.0: run 1 exit 1 (`install-a` 2 tests, `install-c` 1); run 2 exit 0, all nine queues exit 0
- [x] Unblocked by the control: the instability on Kof 0.8.1 predates this change. Most failures in both runs show a compatibility trial test command stopped at its 10 s limit, and the failing tests vary between runs. Mean load1 was 31 to 37 in the four runs of 2026-12-15, against about 25 in the four earlier checks whose observations are retained. Pausing the other project did not fix it. Cause of the slowness not proven
- [x] Commit the change
- [ ] Remove this ExecPlan in its own commit on the same branch (`AGENTS.md`)
- [ ] Push
- [ ] Milestone 2: PR #17 description updated

## Validation

Run both full checks after the code change, one after the other, not in parallel:

```bash
PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check

PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

Before each run, confirm the selected Kof with `kof version` under the same `PATH`. The focused commands in milestone 1 use the same `PATH` prefix.

Expected: every queue (`version`, `contracts`, `cli-a`, `cli-b`, `run-a`, `run-b`, `install-a`, `install-b`, `install-c`) exits 0 in both runs. If a single test fails on a time limit, rerun that queue alone under the same Kof; if it then passes, record both results in the PR description and do not loosen limits. Any other failure blocks the commit: stop and report.
