# Read the run configuration once

## Purpose and success

`kof-mut run` must validate and use the same configuration text. Since commit `83e2ced` (branch `fix/kof-08-compatibility`, pull request #17), `src/main/kof/kofmut/Run.kf:73-76` calls `loadConfig(options)`, which reads and validates `options.config` (`src/main/kof/kofmut/Inputs.kf:71-72`), and then reads the file a second time with `readRequired(options.config)` to get `maxParallelMutants` and `fastJvmCommands` through `configuredParallelism` and `configuredFastJvm` (`src/main/kof/kofmut/JsonShape.kf`). If the file changes between the two reads, an unvalidated value is used. For example, `"maxParallelMutants": 50` would run 50 candidates at once, although `docs/cli.md` limits it to `1..4`. Before `83e2ced`, one read fed both validation and the typed values.

Success: the configuration file is read once per run, and that single text is the one validated and the source of `RunConfig`, `maxParallelMutants` and `fastJvmCommands`. Observable behavior, messages, exits and reports do not change.

## Context and limits

- Work on the existing branch `fix/kof-08-compatibility`, which already has pull request #17 open. Do not create another branch.
- `loadConfig` has two callers: `Run.kf:73` and `InstalledPreflight.kf:11` (`guardedConfig`, which needs only `RunConfig`). Keep `InstalledPreflight.kf` unchanged.
- Kof constraints already recorded in `.agent/README.md`, "Kof compatibility": do not put `Object` fields in a record decoded from JSON, and do not call `.toString()` on `Int?`, `Long?`, `Double?` or `Troolean` locals.
- Follow `AGENTS.md`. Do not add comments that cite this plan.

## Milestones

### 1. One read feeds validation and every configured value

Edits:

- `src/main/kof/kofmut/Inputs.kf`: add `record LoadedConfig(RunConfig config, Int maxParallelMutants, Bool fastJvmCommands)`. Add `LoadedConfig loadRunConfig(RunOptions options)` containing the current body of `loadConfig`, which reads the text once and validates it. It then builds the result from that same text: `configuredParallelism(text)` and `configuredFastJvm(text)`. `loadConfig(options)` becomes `return loadRunConfig(options).config`, so `InstalledPreflight.kf` keeps working. A small variation is fine, as long as the text is read only once per call.
- `src/main/kof/kofmut/Run.kf:73-76`: call `loadRunConfig(options)` once. Take `config`, `maxParallelMutants` and `fastJvm` from its result, and delete the second `readRequired(options.config)`.

Acceptance:

- `grep -n "readRequired(options.config)" src/main -r` lists exactly one line, in `Inputs.kf`. A deterministic behavioral test of a file changing between two reads is not feasible, because no project command runs before configuration loading. This structural check is therefore the evidence for the single read. Record its output.
- The behavior is unchanged. These existing tests pass on Kof 0.8.1 and 0.7.0: "parallel limit rejects original incompatible JSON values before project commands and internal output" and "parallel configuration accepts supported limits and defaults to one without changing JSON v1" (tag `parallel-config`), the `fast-jvm` tests, and "configuration and CLI input errors do not execute project commands" (tag `inputs`).
- They show that both values still come from the configuration: a configured limit of 4 reaches 4 concurrent candidates, and `fastJvmCommands: true` adds the JVM option.

Focused validation, each under both Kof selections shown in Validation:

```bash
kof test src/test/kof/kofmut/Run.kf --tag inputs
kof test src/test/kof/kofmut/Run.kf --tag parallel-config
kof test src/test/kof/kofmut/Run.kf --tag fast-jvm
kof test src/test/kof/kofmut/Run.kf --tag parallel
```

### 2. Correct the pull request description

PR #17's description says, under Decisions: "`Run.kf` reads them once from the configuration text through `configuredParallelism` and `configuredFastJvm`, after `validateConfigShape` has accepted it." Once this plan is done, that statement must be true.

- Update the sentence to name `loadRunConfig`, which reads the file once and builds `RunConfig` and both values from the validated text.
- Add the new validation results to the Validation section, replacing the old ones.
- Use `gh pr edit 17 --body-file <file>`. Keep the rest of the body as it is, without AI attribution.

## Progress

- [x] Milestone 1: `loadRunConfig` and the single read in `Run.kf`
- [x] Focused validation on Kof 0.8.1 and 0.7.0 (tags inputs, parallel-config, fast-jvm, parallel: exit 0 on both)
- [x] Final validation on Kof 0.8.1 (exit 0, nine queues exit 0, no reruns)
- [x] Final validation on Kof 0.7.0 (exit 0, nine queues exit 0, no reruns)
- [ ] Milestone 2: PR #17 description updated
- [ ] Remove this ExecPlan in a commit on the same branch (`AGENTS.md`)

## Validation

The code changes after the previous full validation, so run both checks again, one after the other, not in parallel:

```bash
PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check

PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

Before each run, confirm the selected Kof with `kof version` under the same `PATH`.

Expected: every queue exits 0 in both runs. If a single test fails on a time limit, rerun that queue alone under the same Kof. If it then passes, record both results in the PR description; do not loosen limits. Any other failure blocks delivery.

Record in the PR description:

- the `grep` output from milestone 1;
- the Kof version and the exit status of each queue, for both runs.
