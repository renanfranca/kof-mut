# Restrict mutation to caller provided line ranges

The normative contract is `.agent/specifications/line-range-scope.md`, approved by the maintainer on 2026-12-06. Read it in full before starting. This plan says how to deliver it. When the two disagree, the specification wins: stop and ask the maintainer instead of choosing.

## Purpose and success

Today `kof-mut run --files scope.json` evaluates every mutation candidate of each selected file. A consumer that changed one line of a large file, such as SiFuture changing one line of `Meteor.kf`, pays for every candidate in that file. After this work, a scope entry can be `{"path": "src/math/Calc.kf", "lines": [[4, 4]]}`, and KofMut evaluates only the candidates whose `location.line` lies in those ranges. The report gains a top level `lineRanges` object that states the normalized ranges of each restricted file.

Success is observable through the public CLI and the JSON report:

- a scope of strings only produces the same mutants, discards, counts, status and exit as before, plus `"lineRanges": {}`;
- a restricted file contributes only the candidates on its lines, and `lineRanges` lists its merged, sorted ranges;
- every invalid entry returns exit 2 with a diagnostic that names the entry, before any project command runs;
- `./scripts/check` passes.

## Context and limits

- Repository rules live in `AGENTS.md`. They require Kof logic under `src/main/kof/kofmut/`, the official lexer and parser instead of regular expressions, behavioral tests in Kof, names instead of comments, and public documentation in English and Brazilian Portuguese with untranslated CLI identifiers and JSON fields. Never cite scenario or step numbers from this plan or from the specification in code or comments.
- `./scripts/check` is the only validation entry point. It runs the suites in `src/test/kof/kofmut/` as parallel queues selected by tags such as `check-run-a` and `check-run-b`. A new test MUST carry one of the existing queue tags of its file, or it will not run.
- KofMut refuses Kof 0.8.0 and later before any evaluation (see `.agent/README.md`). Record the active Kof with `kof info --json` at the start and in the final evidence. Do not copy the version into notes.
- KofMut does not read Git. Do not add Git calls.
- Out of scope: changes to SiFuture, limitations restricted by location (deferred in the specification), new CLI flags or configuration keys, any change to statuses or exit codes.

Current code, as read on `main` at `88c47ec`:

- `src/main/kof/kofmut/JsonShape.kf:52`: `validateScopeShape` decodes the scope as `List<Object>` and requires strings.
- `src/main/kof/kofmut/Inputs.kf:86`: `loadScope(RunOptions, RunConfig)` returns `List<String>` after validating each path (normalization, `.kf`, `sourceRoots`, `testRoots`, `inputs`, link rejection), deduplicated and sorted.
- `src/main/kof/kofmut/Run.kf:80`: `run` calls `loadScope` after reserving the report, and only then captures inputs and runs the baseline. Validation errors there become `error/2` with zero commands, which is the behavior invalid ranges need.
- `src/main/kof/kofmut/Run.kf:157-165`: after the baseline, each scope file is scanned with `scanFile`, limitations are added as `file: message`, and every site becomes a `Pending/parse` candidate with id `file:offset:replacement`. This is where line selection belongs.
- `src/main/kof/kofmut/Run.kf:20` and `:316`: the `MutationReport` record and its construction in `finish()`. `lineRanges` is added here.
- `src/main/kof/kofmut/Run.kf:167-170`: status rules. Zero mutants gives `no_mutants`; any limitation gives `incomplete`. They already produce the required statuses once selection filters candidates.
- `src/test/kof/kofmut/Run.kf:191`, test "invalid scope is rejected in full before any project command": the pattern for input errors. It copies `src/test/fixtures/mutation-runner` as a fast fake check and test command, sets `KOF_MUT_OBSERVATIONS` to a directory, and asserts that the directory stays empty, proving that no project command ran.
- `src/test/kof/kofmut/Run.kf:44` and `fixtures/detected`: the pattern for a real run with one arithmetic candidate on `src/math/Calc.kf` line 4.
- `src/main/kof/kofmut/CompatibilityProbe.kf:30`: `record Point(Int x)` is a source that yields exactly one limitation. Reuse it to build the "limitation outside the ranges" fixture.

## Definitions

- **Restricted file:** a scope path that every one of its entries names with an object. A path with at least one string entry is a whole file.
- **Normalized ranges:** the ranges of a restricted file sorted by first line, with overlapping and adjacent ranges merged, so `[[5, 7], [1, 2], [3, 4]]` becomes `[[1, 7]]`.

## Risks

- **JSON decoding on Kof.** Decoding into records with `Object` fields breaks on Kof 0.8 with `JSN006`. Decode the scope as `List<Object>`, as today, and inspect each element: a `java.lang.String`, or a `java.util.Map` whose values are checked by their runtime classes, using the existing `jsonInteger` helper for integers. Kof's known bug §581 (`~/projects/kof/docs/bugs-and-gaps/known-bugs.md`) says nested objects inside `List<Object>` decode as maps on the JVM since 2026-10-03. Confirm this on the active Kof with the first failing test before you build on it. If it does not hold, stop and report instead of switching to a typed record.
- **Line counting.** "Beyond the end of the file" MUST use the same line numbering as `location.line`. A final line terminator does not add a line, and CRLF counts as one terminator. Derive the count from the official lexer or from the same rule it applies, and prove it with the LF and CRLF cases in M2. Never count with a regular expression over the source in production code.
- **Report consumers.** `lineRanges` is a new required field in schema 1. Tests that decode the report into a record must gain the field. SiFuture ignores unknown fields; other consumers are unknown, which is why the documentation must announce the field explicitly.

## Milestones

### M1. Accept, validate and report line ranges

Behavior: the new entry form is accepted or rejected exactly as the specification's "Scope file format", "Validation" and "Repeated paths" sections state, and every published report carries `lineRanges`. Selection does not filter yet.

Edits:

- `src/main/kof/kofmut/JsonShape.kf`: replace `validateScopeShape` with validation that accepts a string or an object with exactly `path` and `lines`, as described in Risks.
- `src/main/kof/kofmut/Inputs.kf`: make `loadScope` return a value carrying the sorted path list (unchanged meaning) and the normalized ranges of each restricted path. Apply every existing path rule to `path`. Reject `lines` that is missing or empty, malformed ranges, `first < 1`, `first > last`, and `last` beyond the file's line count, each with a diagnostic that names the entry.
- `src/main/kof/kofmut/Run.kf`: store the result, add `lineRanges` (path to list of `[first, last]`) to `MutationReport`, and publish `{}` when nothing is restricted or when validation failed.
- `src/test/kof/kofmut/Run.kf`, and `Cli.kf` if it decodes reports: add the field to any report record used by the tests.

Tests to add first, in `src/test/kof/kofmut/Run.kf`, tagged `check-run-a`:

- extend the invalid scope test, or add a sibling that follows its pattern. For each invalid entry, expect exit 2, `status == "error"`, zero candidates, `baseline.check.exitCode == null`, an empty observations directory, `lineRanges` equal to `{}`, and stderr or the limitation naming the entry. Cover: a number entry; an object without `lines`; an object without `path`; an object with an extra field; `lines: []`; `lines: [[3]]`; `lines: [[1, "2"]]`; `[[0, 1]]`; `[[3, 2]]`; one line beyond the file; and a test path inside an object, to prove the path rules still apply.
- a strings only scope keeps the existing expectations and also asserts `lineRanges == {}`. Extend an existing successful run test instead of duplicating one.

Validation: `./scripts/check`. Expected: exit 0, including the new tests.

Acceptance: specification scenarios 1 (field part), 8 and 10, on the active Kof.

### M2. Select candidates by line

Behavior: a restricted file contributes only candidates whose `location.line` lies in its normalized ranges. Excluded candidates appear nowhere in the report. Statuses follow the existing rules.

Edits: `src/main/kof/kofmut/Run.kf`, in the loop at lines 157-165. Keep a site only when its file is unrestricted or its line lies in one of the file's ranges. Leave the limitation loop unchanged, so limitations still apply to the whole file.

Tests to add first, tagged like their neighbors. Use a synthetic `Calc.kf` written by the test, with candidates on known, distinct lines, and the fake `mutation-runner` unless a real compiler is needed:

- **One range:** candidates on lines 2, 4 and 6; the range `[[4, 4]]` yields exactly the line 4 candidates; `lineRanges` is `{"src/math/Calc.kf": [[4, 4]]}`. Assert the ids, not only the count, so that a filter that keeps the wrong line fails.
- **Normalization:** `[[6, 6], [1, 2], [3, 4]]` reports `[[1, 4], [6, 6]]` and yields the candidates of lines 2, 4 and 6.
- **Mixed scope:** a whole file and a restricted file. The whole file keeps all of its candidates, and only the restricted file appears in `lineRanges`.
- **Repeated paths:** the same path as a string and as an object is a whole file and is absent from `lineRanges`. The same path in two objects with `[[2, 2]]` and `[[6, 6]]` yields the candidates of both lines.
- **No candidates:** a range covering only a line without candidates gives `no_mutants`, exit 3, zero limitations.
- **Limitation outside:** `record Point(Int x)` on line 1 and a candidate on line 4, with range `[[4, 4]]`. Expect `incomplete`, exit 3, the limitation present, and the line 4 candidate evaluated.
- **Line count:** a file whose last line is 6 and ends with `\n` accepts `[[6, 6]]` and rejects `[[7, 7]]` with exit 2. The same assertions hold for a CRLF file.

Validation: `./scripts/check`. Expected: exit 0.

Acceptance: specification scenarios 1 to 7 and 9.

### M3. Documentation and final audit

Behavior: the public guides describe the new contract with its exact identifiers.

Edits, each in English and in Brazilian Portuguese (`.pt_BR.md`):

- `docs/cli.md` "Select scope and inputs" and line 32: the object form, the validation errors, repeated paths, and that the whole file is evaluated unless ranges restrict it. KofMut still does not use Git to choose files or lines.
- `docs/report-format.md`: `lineRanges` in the example and in the top level field table; the sentence "version 1 does not promise semantics for schema extensions" reconciled with `lineRanges` as an announced additive field; the consumer procedure comparing `lineRanges` with the requested ranges.
- `docs/llm-guide.md` line 11: how to state a restricted scope, and that a restricted run says nothing about lines outside its ranges.

Validation: `./scripts/check` (the suites include documentation journeys), then the audit in Validation.

Acceptance: every identifier from the specification (`path`, `lines`, `lineRanges`, `no_mutants`, exit 2) appears with the same spelling in both languages.

## Progress

- [x] Record `kof info --json` and `git rev-parse HEAD` at the start (start commit `88c47ec`; Kof checked with `kof info --json`).
- [x] M1: tests written and failing for the expected reason (every report lacked `lineRanges`).
- [x] M1: implementation; focused tests green, full `./scripts/check` run once at the end.
- [x] M2: tests written. The selection filter was written together with M1, so red was proven by disabling the filter: all seven selection tests fail without it and pass with it.
- [x] M2: implementation; focused tests green.
- [x] M3: documentation in both languages.
- [x] Final validation and audit recorded below.

## Validation

Final commands, all of which must succeed before any commit:

1. `kof info --json`, recording the version.
2. `./scripts/check`. Expected: exit 0, and the observations directory printed at the end.
3. `git status --porcelain --untracked-files=all`. Expected: only files this plan names, plus this plan and the specification.

Executor obligations before delivery:

- Recheck each expectation against `.agent/specifications/line-range-scope.md`, separately from checking that the tests prove it.
- For each specification acceptance scenario, record here the test name that covers it and the assertion that distinguishes the correct result from a plausible wrong one, for example asserting ids rather than counts.
- Record any scenario left without coverage, any failing check and any unverified criterion. Do not present them as satisfied.
- Re-read the specification's "Rejected alternatives" and "Deferred" sections and confirm that none of them was implemented.

Planned evidence per scenario:

| Scenario | Planned test (M) | Evidence |
| --- | --- | --- |
| 1 Current format | existing successful run test extended (M1) | same expectations as before, plus `lineRanges == {}` |
| 2 One range | one range (M2) | exact ids on line 4 only |
| 3 Normalization | normalization (M2) | reported ranges `[[1, 4], [6, 6]]`; ids on lines 2, 4, 6 |
| 4 Mixed scope | mixed scope (M2) | whole file count unchanged; only the restricted path in `lineRanges` |
| 5 Repeated paths | repeated paths (M2) | whole file wins; union of two objects |
| 6 No candidates | no candidates (M2) | `no_mutants`, exit 3, no limitations |
| 7 Limitation outside | limitation outside (M2) | `incomplete`, exit 3, limitation present, line 4 candidate evaluated |
| 8 Invalid entries | invalid ranges (M1) | exit 2, `error`, empty observations directory, each case |
| 9 Line count | line count (M2) | LF and CRLF last line accepted, one beyond rejected |
| 10 Kof compatibility | all of the above on the active Kof | `kof info --json` recorded |

Observed results:

| Scenario | Test | Distinguishing assertion |
| --- | --- | --- |
| 1 Current format | "run detects a changed arithmetic result with compiler and suite evidence"; `readRun` requires `lineRanges` in every report | unchanged expectations plus `lineRanges` encoded as `{}` |
| 2 One range | "a line range selects only the candidates on its lines" | exact id list holds only the line 4 candidate |
| 3 Normalization | "unsorted overlapping and adjacent ranges are merged before selection" | `[[6,6],[3,3],[4,5],[4,4]]` reported as `[[3,6]]`; ids of lines 4 and 6 only, line 2 excluded |
| 4 Mixed scope | "a whole file and a restricted file share one scope" | both candidates of the whole file plus only line 4 of the restricted one; only the restricted path in `lineRanges` |
| 5 Repeated paths | "a repeated path is whole when any entry is a string and combined otherwise" | string plus object gives all three ids and `{}`; two objects give lines 2 and 6 and `[[2,2],[6,6]]` |
| 6 No candidates | "ranges without candidates produce no mutants" | `no_mutants`, exit 3, zero limitations, zero discards |
| 7 Limitation outside | "a limitation outside the ranges still keeps the run incomplete" | `incomplete`, exit 3, one limitation, only the line 4 candidate evaluated while line 3 has another |
| 8 Invalid entries | "scope entries with invalid line ranges are rejected in full before any project command" | each of 15 entries: exit 2, `error`, no check exit code, empty observations directory, `lineRanges` `{}`, output names `scope entry 2` |
| 9 Line count | "a range may end on the last line of an LF or CRLF file but not beyond it" | `[[6,6]]` accepted and `[[7,7]]` rejected for LF and CRLF |
| 10 Kof compatibility | all of the above | run on the Kof reported by `kof info --json` (the only Kof KofMut accepts today below 0.8.0 on this machine) |

Final validation (2026-12-06): `kof info --json` recorded; `./scripts/check` exit 0 with every queue at exit 0; `git status` lists only the files this plan names, `docs/usage*.md`, this plan and the specification. A first full run failed only in "parallel runs record phase durations for the baseline and each candidate in index order without changing report or stdout", which pins the exact top level report keys; `lineRanges` was added to its expected list.

Notes:

- Kof list `==` compares references, so the tests compare lists through `json.encode`.
- `docs/usage.md` and `docs/usage.pt_BR.md` were not named by this plan but stated that selection always evaluates whole files; one sentence in each was corrected.
- Rejected alternatives and Deferred items rechecked: no Git reading, no schema version 2, no clamping, excluded candidates are not reported as discards, and limitations still apply to the whole file.
