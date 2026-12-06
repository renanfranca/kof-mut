# Line range scope

**Status:** approved on 2026-12-06, not implemented.

**Source:** requirements agreed in conversation with the maintainer on 2026-12-06. No issue tracker entry exists.

## Purpose

KofMut evaluates every mutation candidate of each selected file. A pull request that changes one line of a large production file pays for every candidate in that file. On SiFuture, the 27 files under `game/` produced 630 mutants in about 15 minutes on the maintainer's machine, and a single file such as `Meteor.kf` produces 26.

This change lets the caller restrict a selected file to line ranges, so a caller that knows which lines changed evaluates only the candidates on those lines.

Success is observable when:

- a scope that names a file with line ranges evaluates only the candidates whose location lies in those ranges;
- a scope written in the current format produces the same evaluation as before, plus the new empty report field;
- the report states which ranges restricted each file.

## Scope

In scope:

- the scope file format accepted by `run --files`;
- validation of the new entries;
- candidate selection by line;
- one new report field;
- public documentation in English and Brazilian Portuguese.

Out of scope:

- reading Git or computing changed lines. The caller computes the ranges;
- changes to SiFuture or any other consumer;
- restricting limitations by location (see [Deferred](#deferred));
- new CLI flags or configuration keys.

Unchanged behavior:

- every rule that applies today to a string entry: path normalization, existence, `.kf` extension, `sourceRoots`, `testRoots`, `inputs`, link rejection and protection of the scope file;
- an empty scope array still produces `no_scope/3` without baseline commands;
- candidate generation, discard rules, evaluation, statuses, counts and exit codes;
- `schemaVersion` stays `1`.

## Scope file format

The scope file is a JSON array. Each entry MUST be one of:

1. a string: a project relative path whose whole file is selected, as today;
2. an object with exactly two fields:
   - `path`: a string, validated by the same rules as a string entry;
   - `lines`: a nonempty array of ranges. Each range is an array of exactly two JSON integers `[first, last]`, both counted from 1 and inclusive.

Example:

```json
[
  "src/math/Calc.kf",
  {"path": "src/math/Geometry.kf", "lines": [[41, 41], [118, 120]]}
]
```

A scope file that contains only strings MUST be accepted exactly as today.

## Validation

KofMut MUST reject the scope, with exit 2 and a terminal diagnostic naming the offending entry, before any project command runs, when:

- an entry is neither a string nor an object;
- an object lacks `path` or `lines`, or contains any other field;
- `path` is not a string or fails the rules for a string entry;
- `lines` is not an array or is empty;
- a range is not an array of exactly two integers;
- a range has `first < 1` or `first > last`;
- a range has `last` greater than the number of lines in the selected file.

The number of lines is the number of lines the official lexer can report for that file: a final line terminator does not start an additional line. Line terminators follow the same rules the lexer uses for `location.line`, including CRLF.

Invalid ranges MUST NOT be clamped, dropped or repaired silently. A range beyond the end of the file usually means the caller computed it from another version of the file.

Validation MUST NOT depend on decoding JSON into records whose fields are typed `Object` or `List<Object>`, because Kof 0.8.0 and later reject mismatched payloads in such fields with `JSN006` before KofMut can validate them. The new format MUST work on every Kof version KofMut accepts when the change lands.

## Repeated paths

The same normalized path MAY appear in several entries.

- If any entry for a path is a string, the whole file is selected and the ranges of other entries for that path are ignored.
- Otherwise the ranges of every entry for that path are combined.

Ranges of a path are normalized: sorted by `first`, with overlapping and adjacent ranges merged. `[[5, 7], [1, 2], [3, 4]]` becomes `[[1, 7]]`.

## Candidate selection

Candidates are generated from the whole file exactly as today. For a restricted file, a candidate is selected only when its `location.line` lies inside one of the file's normalized ranges. `location.line` is the line of the token's first character.

Candidates outside the ranges are not selected. They MUST NOT appear in `mutants` or `discardedCandidates` and MUST NOT affect any count. Selection order, identities and log numbering of the selected candidates follow the existing rules for the selected set.

Limitations keep their current file wide effect: a limitation anywhere in a selected file, inside or outside its ranges, still prevents `complete`.

## Report

`scope` keeps its current meaning: the normalized, deduplicated, sorted list of selected paths, whether restricted or not.

A new top level field is added:

| Field | JSON type | Meaning |
| --- | --- | --- |
| `lineRanges` | object | Maps each restricted path from `scope` to its normalized ranges as arrays of two integers. A path selected as a whole file is absent. `{}` when no path is restricted |

`lineRanges` MUST be present and nonnull in every report KofMut publishes, including `error`, `baseline_failed`, `no_scope` and `no_mutants`. When the scope could not be validated, it is `{}`.

`schemaVersion` stays `1`. The report reference MUST document `lineRanges` as an additive field of version 1 and update the consumer procedure so a consumer that checks identity also compares `lineRanges` with the ranges it requested.

## Statuses

No status or exit code changes.

- A restricted scope whose ranges contain no candidate, with no limitation, yields `no_mutants/3`.
- A restricted file with a limitation outside its ranges still yields `incomplete/3`.

## Responsibility boundary

KofMut does not read Git, diffs or version control state to build ranges. The caller decides which lines to evaluate, for example from `git diff -U0`, and is responsible for computing them on the same file contents KofMut reads.

## Documentation

Update in English and Brazilian Portuguese:

- `docs/cli.md`: the scope file format, validation, repeated paths and the statement that the whole selected file is evaluated unless ranges restrict it;
- `docs/report-format.md`: the `lineRanges` field, the example and the consumer procedure;
- `docs/llm-guide.md`: how to state a restricted scope and that a restricted evaluation says nothing about lines outside its ranges.

CLI identifiers and JSON fields stay untranslated.

## Acceptance scenarios

Each scenario uses synthetic fixtures and is verified through `./scripts/check`.

1. **Current format.** A scope of strings only produces the same mutants, discards, counts, status and exit as before the change, and `lineRanges: {}`.
2. **One range.** A file with candidates on several lines, restricted to one line, yields exactly the candidates on that line, and `lineRanges` lists the normalized range.
3. **Several ranges and normalization.** Unsorted, overlapping and adjacent ranges are reported merged and sorted, and selection matches the merged ranges.
4. **Mixed scope.** One whole file and one restricted file in the same scope: the whole file contributes all of its candidates; the restricted file only those in its ranges.
5. **Repeated paths.** A path given as a string and as an object is evaluated as a whole file and is absent from `lineRanges`. A path given in two objects has its ranges combined.
6. **No candidates in ranges.** Ranges that cover only lines without candidates yield `no_mutants/3`.
7. **Limitation outside the ranges.** A file with an unsupported construct outside the ranges and a candidate inside them yields `incomplete/3` with that limitation.
8. **Invalid entries.** Each case in [Validation](#validation) returns 2 with a diagnostic naming the entry, and no baseline or mutant command runs.
9. **Line count.** A range ending on the last line of a file with a final line terminator is accepted; one line beyond is rejected. The same holds for a CRLF file.
10. **Kof compatibility.** Scenarios 1, 2 and 8 pass on every Kof version KofMut accepts when the change lands.

## Rejected alternatives

- **KofMut reading Git**, for example `--since origin/main`. Same speed as caller provided ranges and a larger change to the contract. Callers such as SiFuture already compute changed files with Git.
- **Report schema version 2.** Would make consumers that require version 1 reject every report for an additive field.
- **Clamping or dropping invalid ranges.** Would hide ranges computed from another version of the file.
- **Reporting excluded candidates as discarded.** Discards mean rejected after selection; excluded candidates were never selected.

## Deferred

**Limitations restricted by location.** A limitation outside the requested ranges could stop blocking `complete`. Deferred by the maintainer on 2026-12-06 because no SiFuture production file produces a limitation today. It requires recording each limitation's extent: Kof's `SourcePosition` holds only the first token of a node, so the end must be derived from the tokens, erring toward a larger extent. Resume when a real limitation blocks a restricted evaluation.
