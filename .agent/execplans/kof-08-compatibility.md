# Make KofMut run on Kof 0.8.x while keeping Kof 0.7.0

## Purpose and success

Today KofMut fails its own compatibility preparation when Kof 0.8.0 or 0.8.1 is selected on PATH, so every evaluation with those versions stops before any project command. After this work a user with Kof 0.8.1 on PATH runs `kof-mut run` and gets the same reports, exits and error messages as with Kof 0.7.0. Kof 0.7.0 keeps working unchanged. The release is KofMut `0.3.1`.

Success is observable when `./scripts/check` passes with Kof 0.8.1 first on PATH and also with Kof 0.7.0 first on PATH (exact commands in Validation).

## Context and limits

Two independent Kof 0.8 behaviors break KofMut. Both were reproduced outside the repository with minimal programs, and a scratch prototype of the fix below passed the suite on 0.8.1 (8 of 9 queues; the ninth failed only on a load sensitive time limit and passed alone on 0.7.0 and 0.8.1).

1. **JSON into `Object` fields.** On the JVM target since Kof 0.8.0, `json.decode<T>` into a record field typed `Object`, or into the elements of a `List<Object>` field, throws `JSN006: json.decode expected an array but the payload is a number` for every value that is not a JSON array, even a valid one. This is a Kof bug, reported as https://github.com/KofLang/Kof4j/issues/1217. `src/main/kof/kofmut/JsonShape.kf` reads the configuration (`ConfigShape`) and the `kof check --json` output (`CheckShape`, `DiagnosticShape`) exactly this way, and `src/main/kof/kofmut/Inputs.kf` declares `RunConfig.maxParallelMutants` and `RunConfig.fastJvmCommands` as `Object`. Decoding the whole document as `json.decode<Map<String, Object>>` works on 0.7.0, 0.8.0 and 0.8.1, and so does a top level `json.decode<List<Object>>` (used by `validateScopeShape`; the scope tests passed on 0.8.1 in the prototype).
2. **`String.split` is literal.** Kof 0.8 decision `D-SPLIT-LITERAL` (§742; source `kof-compiler/src/main/java/dev/kof/compiler/StringLiteralSplit.java` in KofLang/Kof4j) makes the separator a literal string on the JVM, no longer a regular expression. `src/main/kof/kofmut/Evidence.kf:70` calls `split("\\s+")` on `/proc/<pid>/stat` and then fails with `Invalid /proc process metadata`. `src/test/kof/kofmut/Cli.kf:661` calls `split(" +")` on `ps` output. On 0.7.0 a single space separator behaves the same as a literal one, so `split(" ")` is correct on both versions. The `/proc/<pid>/stat` fields after `") "` are separated by single spaces.

Why the raw value is read at all: `docs/cli.md` (configuration table and the paragraph "Numbers must retain integer form before typed decoding") requires KofMut to reject values such as `"60000"`, `1.0`, `1e0`, `true` or an overflowing integer in integer fields with exit 2. Kof's typed decode coerces some of these silently, so validation must see the original JSON value before the typed `json.decode<RunConfig>`. Reading through `Map<String, Object>` is the permanent design, not a temporary workaround: even after #1217 is fixed, `Object` fields would still fail on 0.8.0 and 0.8.1.

Limits:

- Do not change any user visible message, exit code, report field or the JSON schema version. Every existing message in `JsonShape.kf` stays byte identical.
- Do not use `Int?`, `Long?`, `Double?` or `Troolean` locals with `.toString()` in the new code: on the JVM it fails to load with `VerifyError` or crashes the compiler on every Kof from 0.6.4 to 0.8.1 (Kof issue https://github.com/KofLang/Kof4j/issues/1218). Use `Object` values from the map, or `"" + value`.
- Kof 0.7.0 does not narrow a nullable after `x == null || ...`; test for `null` in a separate `if` first, as the current code does.
- Follow `AGENTS.md`: behavioral tests in Kof, no new grammar, no version allowlist, no comments that cite this plan.
- Do not touch files outside the repository. Removing 0.8.0 and 0.8.1 from `SKIP_KOF_VERSIONS` in `~/.config/kof-main-sync/config` is the user's action after merge.
- Check which Kof installations exist with `ls ~/.local/share/kof/`; do not assume.

## Milestones

### 1. Read configuration and check output without `Object` record fields

Behavior: with Kof 0.8.1 on PATH, configuration and `kof check --json` validation accept valid input and reject invalid input with the same messages as on 0.7.0.

Edits:

- `src/main/kof/kofmut/JsonShape.kf`: remove `ConfigShape`, `CheckShape` and `DiagnosticShape`. `validateConfigShape` and `validateCheckShape` decode with `json.decode<Map<String, Object>>` and read each field with `get`. `requireStrings` takes an `Object?`, rejects `null` or a non `List` with the existing "Expected a JSON string array" message, then checks each element. Each diagnostic must be a `Map` whose `code`, `severity` and `message` are strings; otherwise throw the existing "Invalid check diagnostic". Add `Int configuredParallelism(String jsonText)` (absent or `null` means 1) and `Bool configuredFastJvm(String jsonText)` (true only for JSON `true`). Both run after `validateConfigShape` has accepted the text.
- `src/main/kof/kofmut/Inputs.kf`: drop `maxParallelMutants` and `fastJvmCommands` from `RunConfig` and delete `fastJvmCommandsEnabled`. Unknown keys stay ignored by the typed decode, as before.
- `src/main/kof/kofmut/Run.kf`: after `loadConfig`, read the configuration text once with `readRequired(options.config)` and set `maxParallelMutants` and a new `Bool fastJvm` field from the two functions above; pass `fastJvm` to the four `executeCommand` calls.

Validation (with Kof 0.8.1 first on PATH, see Validation for the prefix): `kof test src/test/kof/kofmut/Run.kf --tag check-run-a` and `--tag check-run-b` pass.

Acceptance: the existing tests below pass on 0.8.1 and 0.7.0 without edits to their expectations. They already assert the contract from `docs/cli.md`:

- Run.kf:438 "configuration and CLI input errors do not execute project commands"
- Run.kf:660 "invalid configuration refuses every internal report before touching bytes or directories"
- Run.kf:749 "check counters are validated before narrowing on baseline and variants"
- Run.kf:1212 "parallel limit rejects original incompatible JSON values before project commands and internal output"
- Run.kf:1243 "parallel configuration accepts supported limits and defaults to one without changing JSON v1"
- Run.kf:2085 "zero budget requires explicit integer configuration and reaches baseline and all candidates"
- the `fastJvmCommands` tests (find them with `grep -n fastJvmCommands src/test/kof/kofmut/*.kf`)

Coverage gaps the executor must check, and close with a behavioral test through `kof-mut run` if they are uncovered:

- (a) A configuration whose top level is a JSON array or a string must still exit 2 before any project command. Before this work the typed record decode rejected it; with the map, confirm the decode still throws on 0.7.0 and 0.8.1.
- (b) A check output whose `diagnostics` element is not an object, for example `"diagnostics": [1]`, must give "Invalid check diagnostic" and must not approve the baseline.

### 2. Parse process metadata without regular expressions

Behavior: on Kof 0.8.1, KofMut recognizes live process group members, so timeouts, INT/TERM cleanup and active group checks behave as on 0.7.0.

Edits:

- `src/main/kof/kofmut/Evidence.kf:70`: `split(" ")` instead of `split("\\s+")`.
- `src/test/kof/kofmut/Cli.kf:661`: split the `ps` row on `" "` and skip empty pieces when picking columns, without `replaceAll` or any regular expression.
- Search for other regular expression separators that would now be literal: `grep -n 'split("' src -r | grep -v 'split("[^"\\]*")'` plus a manual look at any separator with `+`, `*`, `\\s`, `[` or `|`. Fix any found the same way.

Validation (Kof 0.8.1): `kof test src/test/kof/kofmut/Run.kf --tag timeout`, `--tag m3` and `kof test src/test/kof/kofmut/Cli.kf` with its queue tags as listed in `scripts/check`.

Acceptance: the timeout and INT/TERM tests (Run.kf:299, Run.kf:1018, Run.kf:1800) and the Cli.kf queues pass on 0.8.1 and 0.7.0. To show that the check discriminates, run one of them on 0.8.1 before the `Evidence.kf` edit and record which fail with `Invalid /proc process metadata`. This plan has not established which tests fail.

### 3. Release 0.3.1 and update documentation

Edits:

- `VERSION`: `0.3.1`. Tests read the expected version from this file.
- `README.md` and `README.pt_BR.md` line 7, `docs/report-format.md` and `docs/report-format.pt_BR.md` (the `toolVersion` example and table row): `0.3.0` becomes `0.3.1`. Confirm nothing else names the version with `grep -rn "0\.3\.0" README* docs src`.
- `docs/installation.md` and `docs/installation.pt_BR.md`: after the Kof 0.6.8 paragraph, add one paragraph in the same style: packages older than 0.3.1 cannot prepare Kof 0.8.0 or later (compatibility preparation fails); rerun the installer from a checkout with 0.3.1 using the same prefix.
- `.agent/README.md`, section "Kof compatibility": rewrite it. KofMut works with 0.7.0 and 0.8.x; JSON validation reads `Map<String, Object>` on purpose (link #1217 and explain that `Object` record fields fail on the 0.8 JVM); `String.split` is literal since 0.8; avoid `.toString()` on nullable numbers (#1218). Keep the example of running the check with a chosen Kof first on PATH and `KOF_MUT_COMPATIBILITY_OTHER`.

Validation: `grep -rn "0\.3\.0" README* docs src` returns nothing; both language versions of each edited document say the same thing.

## Progress

- [x] Milestone 1: JSON validation through `Map<String, Object>`
- [x] Milestone 1: coverage gaps (a) and (b) checked, tests added if uncovered: (a) top level array, string and `null` configurations added to "configuration and CLI input errors do not execute project commands"; (b) `diagnostics` values `[1]`, `[null]`, a non string `code` and `{}` added to "check counters and diagnostics are validated before narrowing on baseline and variants" (renamed), through a `diagnostics` field in the `counter` mode of `src/test/fixtures/mutation-runner`
- [x] Milestone 2: literal `split` in `Evidence.kf` and `Cli.kf`, other separators searched
- [x] Milestone 3: VERSION 0.3.1 and documentation; `docs/cli.md` and `docs/cli.pt_BR.md` also named 0.3.0 and were updated
- [x] Final validation on Kof 0.8.1: `kof version` printed `kof 0.8.1` (other: `kof 0.8.0`); `./scripts/check` exit 0; queues version, contracts, cli-a, cli-b, run-a, run-b, install-a, install-b, install-c all exit 0, no reruns needed. Manual end to end with `./install.sh --prefix` in a scratch directory: `kof-mut run` on `fixtures/survived` exited 1 (expected for that fixture) with report `toolVersion` `0.3.1`, `kofVersion` `0.8.1`, status `complete`
- [x] Final validation on Kof 0.7.0: `kof version` printed `kof 0.7.0` (other: `kof 0.6.4`); `./scripts/check` exit 0; all nine queues exit 0, no reruns needed
- [ ] Remove this ExecPlan in the pull request that completes the work (`AGENTS.md`)

## Lessons learned

- On Kof 0.7.0, `json.decode<Map<String, Object>>` of a top level array, string or `null` returns an empty map instead of throwing; on 0.8.1 it throws `JSN006`. Both still reject with exit 2 because the empty map lacks `schemaVersion`. The "configuration and CLI input errors" test now includes these three documents.
- Kof `instanceof List` is not accepted (`SEM011`); `instanceof java.util.Collection` with `toArray()` works on 0.7.0 and 0.8.1.
- Before the `Evidence.kf` edit, on Kof 0.8.1 every test that goes through `kof-mut run` failed: compatibility preparation itself failed with `compatibility killed verification failed`, whose `killed.stdout` showed `Invalid /proc process metadata`. Observed with `kof test src/test/kof/kofmut/Run.kf --tag counters` after milestone 1.

## Validation

Final validation, both must pass. Each takes about 17 minutes; run them one after the other, not in parallel, because load causes known timing failures (see `.agent/README.md`, "Things that are easy to get wrong").

```bash
PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check

PATH="$HOME/.local/share/kof/kof-0.7.0-linux-x86_64/bin:$PATH" \
KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.6.4-linux-x86_64/bin" \
LC_ALL=C.UTF-8 ./scripts/check
```

Before each run, confirm the selected Kof with `kof version` under the same `PATH`.

Expected: every queue exits 0 in both runs. If a single test fails by a time limit (for example "cache is reused and invalidated by VERSION and source contents" or the `compatibility-limits` trial), rerun that queue alone under the same Kof. If it passes alone, record the failure and the passing rerun in the pull request description; do not loosen time limits. Any other failure blocks delivery.

Evidence to record in the pull request description, per criterion: the command, the Kof version printed by `kof version`, and each queue's exit status, for both runs; for coverage gaps (a) and (b), the test that covers each one (existing or added). Recheck against `docs/cli.md` that every rejected value still returns exit 2 with an unchanged message, separately from the suite passing.

A manual end-to-end check on 0.8.1: run `./install.sh` with the 0.8.1 `PATH` above, then run the installed `kof-mut run` on `fixtures/survived` as `docs/usage.md` shows. Expected: compatibility preparation finishes, and the report's `toolVersion` is `0.3.1` and its `kofVersion` is `0.8.1`.

## Risks

- Large integers: `docs/cli.md` requires rejecting overflowing integers. If `Map<String, Object>` yields a type other than `Integer` or `Long` for them on some Kof version, `jsonInteger` rejects it, which matches the contract. Run.kf:1212 and Run.kf:2085 cover this; confirm they pass on both versions.
- Rollback: the change is confined to KofMut sources. Reinstalling 0.3.0 restores the previous behavior, which only works with Kof 0.7.0 or older.
