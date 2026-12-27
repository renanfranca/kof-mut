# KofMut maintainer notes

Current state for maintainers and agents. Product documentation starts at [README](../README.md) ([Português](../README.pt_BR.md)); installed documentation does not depend on this directory. Rewrite this file when the state changes; do not append a log.

## Validate

`./scripts/check` is the validation entry point. It runs the test suites as parallel queues plus a coverage guard that fails when the queue tags do not cover every test of a file, and takes 22 to 24 minutes. Each check first removes scratch entries under `.agent/tmp/` older than 7 days, never touching `perf/`; an entry it cannot remove is reported and does not stop the check; run `scripts/prune-scratch .agent/tmp 7` to do the same by hand. Focused runs: `kof test src/test/kof/kofmut/Run.kf --tag check-run-a` (or another queue tag).

## Kof compatibility

- KofMut works with Kof 0.7.0 and 0.8.x. Check which one is active with `kof version`.
- Configuration and `kof check --json` output are validated from `json.decode<Map<String, Object>>` on purpose, in `src/main/kof/kofmut/JsonShape.kf`. The validation must see the original JSON value to reject `"60000"`, `1.0` or `true` in integer fields, and on the Kof 0.8 JVM a record field typed `Object` or `List<Object>` throws `JSN006` even for valid payloads (https://github.com/KofLang/Kof4j/issues/1217). On Kof 0.7.0 a top level array, string or `null` decodes to an empty map instead of throwing, so missing required fields must keep rejecting.
- `String.split` takes a literal separator since Kof 0.8 and a regular expression before. Use separators that mean the same in both, such as `" "`, `"\n"` or `"\t"`, and skip empty pieces when needed.
- Do not call `.toString()` on `Int?`, `Long?`, `Double?` or `Troolean` locals: on the JVM it fails with `VerifyError` or crashes the compiler from Kof 0.6.4 to 0.8.1 (https://github.com/KofLang/Kof4j/issues/1218). Use the `Object` value from the map or `"" + value`.
- The install tests need a second compatible installation in `KOF_MUT_COMPATIBILITY_OTHER` and a UTF-8 locale. Run the check with a chosen Kof first on PATH, for example:

  ```bash
  PATH="$HOME/.local/share/kof/kof-0.8.1-linux-x86_64/bin:$PATH" \
  KOF_MUT_COMPATIBILITY_OTHER="$HOME/.local/share/kof/kof-0.8.0-linux-x86_64/bin" \
  LC_ALL=C.UTF-8 ./scripts/check
  ```

## Things that are easy to get wrong

- **Timing bounds in cleanup tests.** With a per command timeout, three cleanup tests measure from the blocked command's start (the fixture's `ready-<candidate>-test` file), not from the run's start, because startup and baseline take 1 to 2 s under the check's own load. The bound is `timeout + 3500` ms; a restarted 2000 ms cleanup deadline measured +3995 to +4206 ms, so the margin is about 500 ms. Do not loosen it.
- **`mkdir` is not a lock on this machine.** `/usr/bin/mkdir` is uutils coreutils, and two concurrent calls on the same path can both succeed. Test fixtures that need mutual exclusion use `flock`.
- **Background launches from a script break the INT/TERM tests.** A non interactive bash script that starts `kof test` or `./scripts/check` with `&` gives them SIGINT and SIGQUIT ignored (`SigIgn` 0x6 in `/proc/<pid>/status`), and bash cannot trap a signal that was ignored at entry. Every INT/TERM test then fails with messages such as `installer did not terminate` or `wrong early cancellation exit: 143`. Wrap each background command in `env --default-signal=INT,QUIT`.
- **Two bash pitfalls in signal cleanup.** First, `$(...)` inside an EXIT trap that runs after INT/TERM interrupted a `read -t` makes bash 5.3.9 crash with SIGSEGV (exit 139, apport logs `signal 11`); a mock outside the checkout crashed in up to 98% of runs under CPU contention. `install.sh` and `scripts/supervise` therefore time their cleanup waits with `EPOCHREALTIME`, and both wait up to 2 s for the killed group to exit after `KILL`. Second, `EPOCHREALTIME` uses the locale's decimal separator: under `en_DK.utf8` or `pt_BR` it has a comma, which inside `(( ))` is the comma operator, so `${EPOCHREALTIME/./}` silently yields only the microseconds. Keep only its digits with `${EPOCHREALTIME//[!0-9]/}`.
- **The slow compilation test can fail inside its compatibility trial, not at the compile deadline.** "slow compilation and mutation trials retain real behavioral approval" (`Cli.kf`, tag `compatibility-limits`) runs an internal mutation trial whose commands have 10 s each, with 1.5 s added per command. Trial commands always use the fast JVM option (`-XX:TieredStopAtLevel=1`), because under the check's own load a trial `kof test` with the default JVM can pass 10 s ([measurements](performance.md#compatibility-trial)). If a trial command still passes that limit, the failure says `compatibility killed verification failed` and prints the trial's `timings.tsv`. The `compile exceeded its command deadline (30000 ms maximum)` line just above it belongs to the preceding test, which triggers it on purpose.
- **The installed `kof-mut` is a separate copy.** It changes only when `./install.sh` runs again. KofMut ignores unknown configuration keys, so an older installation silently ignores a newer key such as `fastJvmCommands` or `warmTestCompiler`.
- **The warm test compiler.** `warmTestCompiler` runs `kofmut.TestCompilerEntry` (`src/main/kof/kofmut/TestCompilerEntry.kf`) as one long lived process per slot, driven by `src/main/kof/kofmut/TestCompiler.kf`. Each process starts with `-Xmx768m` unless `JAVA_TOOL_OPTIONS` already sets `-Xmx`, `-XX:MaxHeapSize=` or `-XX:MaxRAMPercentage=`. The Kof compiler is not thread safe: four threads in one JVM gave random `Internal compiler error: frame crash` failures, so never share one process between slots. Do not give that process the fast JVM option: with `-XX:TieredStopAtLevel=1` a run that took about 75 s had not finished after 160 s. Test output on this path is the child's raw bytes, not the UTF-8 that `kof test` prints again, so reading it can fail; such an exception falls back to the configured commands unless the run was cancelled or `RunResources` closed admission (`fallbackAllowed`). The tests find leftover compiler processes by an environment marker in `/proc/*/environ`.
- **Mutant schemata.** `mutantSchemata` rewrites selected sites in Kof (`src/main/kof/kofmut/SchemataRewrite.kf`) with a flat chain-root rewrite for maximal unparenthesized `&&`/`||` chains so every `IfExpr` condition is `KofMutSwitch.is(id)` (avoiding the Kof 0.8.1 implicit-`this` `VerifyError` and preserving raw-token precedence). It compiles once in a short lived `kofmut.SchemataCompilerEntry` (`-Xmx768m`), refuses suites declaring any of the six zero-arg `void` lifecycle hooks, and runs covered mutants in a demand scaled pool of `kofmut.SchemataWorkerEntry` processes (`-Xmx512m`) using a fresh `URLClassLoader` over an isolated jar-only parent loader (so KofMut's `Default.Main` cannot shadow the project's `Default.Main`). Workers redirect `System.out`/`System.err` to their log files and send `@@KM@@ ` framed protocol messages on the original stdout pipe. On Kof 0.7.0, keep reflective lookups for `Process.getInputStream`, `ClassLoader.getPlatformClassLoader` and `Throwable.getCause`, zero-arg `String.getBytes()`, `PrintStream(OutputStream, boolean, String)` and manual list joining.

## Performance

See [performance.md](performance.md): where the time goes, measured results, the identity check and how to measure.

## Records and history

- Pending work is tracked outside this repository, not here.
- An ExecPlan lives in `.agent/execplans/` only while its branch is open; the pull request that completes the work removes it.
- Older plans, validation records and manifests are preserved in the tag `agent-records-2026-12`. List them with `git ls-tree -r --name-only agent-records-2026-12 .agent` and read one with `git show agent-records-2026-12:<path>`. The original root EXECPLAN is at `git show 6764595:EXECPLAN.md`.
