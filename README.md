# pjh_cli

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/pjh456/pjh_cli/blob/main/LICENSE)

C++20 CLI library with Rust-style error handling. Compile-time option keys, subcommand tree, fuzzy matching, and REPL mode.

## Requirements

- C++20 compiler
- CMake 3.20+
- `pjh_result` 0.2.0 or compatible — required, transitive (`PUBLIC`) dependency
- `pjh_platform` 0.2.0 or compatible — required, private compile dependency
  (linked `PRIVATE`, not part of the usage requirements)
- Network access on a clean configure (CMake fetches the pinned dependencies)

## Dependencies

`pjh_result` supplies `Result<T, E>` / `Option<T>` and is linked `PUBLIC`
(consumers inherit it). CMake resolves it in one of two ways:

1. **Installed** — if `find_package(pjh_result 0.2.0 CONFIG)` finds a
   compatible package (same major, version >= 0.2.0), it is used as-is.
2. **Fetched** — otherwise `FetchContent` clones
   `https://github.com/pjh456/pjh_result.git` and checks out the release tag
   `v0.2.0`.

Upgrade note: `pjh_result` 0.2.0 adds `Context` / `Diagnostic`, which the
`CliError` integration relies on, so an installed 0.1.0 is no longer
sufficient. Install or fetch 0.2.0 (or newer in the same major) instead.

`pjh_platform` is a `PRIVATE` compile dependency used by `src/env.cpp`,
`src/console/tty_terminal.cpp`, and `src/console/file_history.cpp` (the
environment capture moved out of the public header, so no platform header
reaches a consumer). CMake resolves it in this order:

1. **Target already defined** — a parent project that already
   `add_subdirectory(pjh_platform)` (or otherwise defines the `pjh_platform`
   target) is used as-is; `pjh_cli` never fetches in this case.
2. **Installed** — if `find_package(pjh_platform 0.2.0 CONFIG)` finds a
   compatible package (same major, version >= 0.2.0), it is used as-is.
3. **Fetched (top-level only)** — when `pjh_cli` is the top-level project,
   `FetchContent` clones `https://github.com/pjh456/pjh_platform.git` and
   checks out `v0.2.0`.

A subproject never fetches: if neither the target nor an installed package is
available, configuration stops with a `FATAL_ERROR` telling you to add
`pjh_platform` before `pjh_cli`.

For an offline or byte-reproducible configure, install `pjh_result` and
`pjh_platform` first and configure with `-DCMAKE_PREFIX_PATH=<prefix>` so the
installed paths are taken. The installed package config calls
`find_dependency(pjh_result 0.2.0)` and `find_dependency(pjh_platform 0.2.0)`,
so an installed consumer must have both discoverable.

When tests are enabled (`PJH_CLI_BUILD_TESTS=ON`, the default at top level),
`doctest` `v2.5.0` is fetched the same way (`tests/CMakeLists.txt`).

## Usage

### Options (named)

```cpp
App app("myapp", "1.0.0", "Description");

// Flag (bool → no value consumed)
app.option<fixed_string("verbose")>("--verbose", 'v', "Verbose output").boolean();

// Valued option with default
app.option<fixed_string("port")>("--port", 'p', "Port number", 8080);

// Required option
app.option<fixed_string("token")>("--token", "API token").str().required();

// Counting flag (-VVV → 3)
app.option<fixed_string("verbosity")>("--verbosity", 'V', "Verbosity level").count();

// Enum option with string mapping
enum class Color { red, green, blue };
app.option<fixed_string("color")>("--color", 'c', "Color")
    .enum_type<Color>()
    .mapping({{"red", Color::red}, {"green", Color::green}})
    .default_value(Color::red);

// Negatable flag (--no-xxx)
app.option<fixed_string("compress")>("--compress", "Compress output").boolean().negatable();

// Repeatable option (--opt a --opt b)
app.option<fixed_string("include")>("--include", 'I', "Include path").path().repeatable();

// Numeric option with range validation
app.option<fixed_string("level")>("--level", 'l', "Log level").integer().min(0).max(7);

// Env-var fallback (CLI > env > default)
app.option<fixed_string("host")>("--host", "Host").str().env("MYAPP_HOST").required();
// Quiet flag (grouped with --verbose below)
app.option<fixed_string("quiet")>("--quiet", 'q', "Suppress output").boolean();
// Option group (mutual exclusion / requirement)
app.group<fixed_string("verbose"), fixed_string("quiet")>().at_most_one();

auto r = app.parse(argc, argv);
if (r.is_err()) { /* r.unwrap_err().what() */ return 1; }

auto &ctx = r.unwrap();
if (ctx.help_requested())
{
    std::cout << ctx.help_text();
    return 0;
}
if (ctx.version_requested())
{
    std::cout << ctx.version_text();
    return 0;
}
int port = ctx.get<int, fixed_string("port")>();
auto color = ctx.get_enum<Color, fixed_string("color")>();
```

Valued short options accept `-p 8080`, `-p8080`, and `-p=8080`
interchangeably; exactly one leading `=` is stripped, so `-p==x` yields the
literal value `=x`. An empty compact value (`-p=`) is a missing value, and a
value on a flag or count option (`-v=1`) is rejected, mirroring the long
`--opt=` forms.

Integer and floating-point values accept one optional leading `+`;
floating-point values must be finite (`nan`/`inf`/`infinity` are rejected as
invalid values).

Registering a second option with the same normalized long name or the same
non-zero short character on the same command throws `LogicError` at
construction. Reusing a name on a different command in the tree is allowed:
the nearest declaration wins at parse time.

### Help and version

`parse()` / `parse_fuzzy()` never print help or version and never exit. When
`--help` / `-h` or `--version` is seen, parsing stops early and the returned `Ok`
context has `help_requested()` / `version_requested()` set (with pre-formatted
`help_text()` / `version_text()`). Callers of `parse()` must dispatch on those
predicates themselves; `app.run()` / `app.run_fuzzy()` perform the dispatch
automatically (see One-shot execution below).

`--help` / `-h` / `--version` are reserved and take precedence over user options.
Registering a long option named `help` or `version`, or a short option `-h`,
throws `LogicError` at construction. Use another short character (for example
`-H` for `--host`) or a different long name.

Dispatch on those predicates **before** reading any value: the meta-flag path
skips `ParseFinalizer`, so defaults and environment fallbacks are not applied and
`ctx.get()` may throw `LogicError`.

```cpp
auto &ctx = r.unwrap();
if (ctx.help_requested())
{
    std::cout << ctx.help_text();
    return 0;
}
if (ctx.version_requested())
{
    std::cout << ctx.version_text();
    return 0;
}
// safe to read values from here
```

The batch `--help` / `-h` text is rendered by `help_formatter()`, defaulting to
`HelpFormatter::format_help`. Inject a custom renderer (an empty return falls
back to `HelpFormatter::format_help`, so a help request always yields text):

```cpp
app.set_help_formatter([](const BaseCommand &cmd) {
    return my_render_help(cmd);
});
```

`Parser::parse_command(root, args, max_fuzzy_distance, help_fmt)` exposes the
same seam to direct `Parser` users. The REPL's `help` command keeps using its own
injected navigation formatter.

`format_help` annotates options with `(required)`, `(env: VAR)`, `(default: X)`,
`(negatable)`, `(counting)`, and `(repeatable)`, in that order, in the Options and
Inherited Options tables.

### One-shot execution (run / run_fuzzy)

```cpp
int main(int argc, char **argv)
{
    App app("hello", "1.0.0", "Minimal greeting example");
    app.option<fixed_string("name")>("--name", 'n', "Who to greet",
                                     std::string("world"));
    app.action(
        [](ParseContext &ctx) -> CliResult<void>
        {
            std::cout << "Hello, " << ctx.get<std::string, fixed_string("name")>()
                      << "!\n";
            return CliResult<void>::Ok();
        });
    return app.run(argc, argv);
}
```

`run()` parses (exact subcommand matching; `run_fuzzy()` corrects typos within
distance 3), prints `help_text()` / `version_text()` to the output stream on
`--help` / `--version`, executes the matched action, prints any error to the
error stream as `what() << "\n"`, and returns an exit code: `0` on success or
help/version, `1` when the action failed with an `ErrorKind::Runtime` error,
`2` on a parse/validation failure (`ErrorKind::Parse`).  It never calls
`std::exit` and never catches exceptions; `parse()` remains the low-level API
and `run()` is opt-in.  The no-argument overloads use `std::cout` / `std::cerr`;
`run(argc, argv, out, err)` / `run_fuzzy(argc, argv, out, err)` route through
injected streams.

### Structured / non-printing execution (run_quiet / run_fuzzy_quiet)

`run_quiet(argc, argv)` / `run_fuzzy_quiet(argc, argv)` parse and execute like
`run()` but write nothing and return an `AppRunResult` instead of an exit code:

```cpp
App app("hello", "1.0.0", "Minimal greeting example");
auto result = app.run_fuzzy_quiet(argc, argv);
if (result.kind == AppRunResult::Kind::Help ||
    result.kind == AppRunResult::Kind::Version)
{
    std::cout << result.text;
    return 0;
}
if (result.error.is_some())
{
    // Reuse the REPL's localisation formatter, or render generically:
    std::cerr << pjh::result::render(result.error.unwrap().diagnostic()) << "\n";
}
return result.exit_code();
```

`AppRunResult` carries `kind` (`Success` / `Help` / `Version` / `NoCommand` /
`ParseError` / `RuntimeError`), `text` (the help/version payload, empty
otherwise) and an optional `CliError`; `exit_code()` maps to the same `0`/`1`/`2`
contract as `run()`.  The framework does not print and never calls `std::exit`;
the matched action's own direct `std::cout` output is not captured.
`CliError::tag()` / `diagnostic()` let embedders localise failures without
copying the tag into the result.

### Positional arguments

```cpp
LeafCommand cmd("copy", "Copy files");
cmd.arg<std::string, 0>("source", "Source file").required();
cmd.arg<std::string, 1>("dest", "Destination path").required();

// Access by compile-time index
auto src = ctx.get<std::string, 0>();
```

Positional arguments are registered strictly in ascending order starting at `0`:
each `Index` must equal the current number of registered arguments
(`args().size()`).  A duplicate, skipped, out-of-order, or oversized index throws
`LogicError` at registration and leaves the already-registered arguments unchanged.

### Subcommands

```cpp
auto &server = app.add_branch("server", "Server management");
server.add_leaf("start", "Start server");
server.add_leaf("stop", "Stop server");

// Parse walks the tree; the deepest command is ctx.matched_command()
std::cout << MatchedPathResolver::to_path_string(ctx.matched_command());

// Structured path info
MatchedPath path = MatchedPathResolver::to_path_info(ctx.matched_command());
for (auto &name : path.commands) { /* "server", "start" */ }
```

### Ancestor options after descent

An option declared on a parent command (including the root `App`) is accepted
after a subcommand and readable from the leaf context: if the root declares
`--port`, then `app server --port 8080` sets it even though `server` does not
declare it.  Resolution walks the current command and its ancestors with the
nearest declaration winning; the value is stored in the declaring command's
context, so repeatable/counting ancestor options accumulate across descent
(`app --tag a server --tag b` yields `{a, b}`).  Siblings and descendants stay
invisible and unknown tokens still error.  Help lists inherited options in a
separate `Inherited Options` section; Tab name completion and hints include
ancestor options (nearest declaration wins, with a partially shadowed spelling
shown under its free form); the usage line still shows only the current
command's options.

### Actions

```cpp
auto &cmd = app.add_leaf("greet", "Say hello");
cmd.arg<std::string, 0>("name", "Who to greet").required();
cmd.action([](ParseContext &ctx) -> CliResult<void>
{
    std::cout << "Hello, " << ctx.get<std::string, 0>() << "\n";
    return CliResult<void>::Ok();
});
```

### REPL mode

```cpp
InteractiveConsole console(app, "> ");
console.run();
// Type ? to list subcommands, ?query to search,
// help / --help / -h for formatted help
```

When stdin and stdout are both interactive TTYs, `run()` reads keys in raw mode
and Tab completes the token under the cursor: subcommand names, option names, and
option **values** registered with `.completer(fn)`.  A unique candidate is
appended (with a trailing space); zero or several candidates print the candidate
list and a `HintBuilder` hint, then redraw the prompt.  Up/Down recall the
previous/next line from the injected `IHistory` (`InMemoryHistory` by default,
`RingBufferHistory` for bounded storage, `FileHistory` for history that survives
restarts, `NoOpHistory` to disable) and restore the draft typed before
the first Up when Down passes the newest entry.
Line editing supports cursor movement: Left/Right move one UTF-8 code point,
Home/End jump to the start/end of the line, Delete removes the code point under
the cursor, and Ctrl/Alt-Left/Right move one word at a time (a word is an ASCII
alphanumeric run, `_`, or any non-ASCII code point).  Every edit stays on a
UTF-8 code-point boundary; as with backspace, cursor movement counts code points
rather than terminal columns, so double-width glyphs may shift the visible
cursor by one column.
Every submitted non-empty line is recorded — including `help`/`?` meta lines and
lines that fail to parse — so Up can recall a typo and fix it.
`FileHistory` (granular include
`#include <pjh_cli/console/file_history.hpp>`) stores one entry per line in the
backing file, appending each stored line the moment it is recorded, so a crash
or restart loses at most the in-flight line; a missing or unreadable file
starts an empty history and write failures are silent.  `max_entries` bounds
both memory and the file (`0` = unlimited), and the path is used verbatim
(no `~` expansion, parent directories are not created):

```cpp
#include <pjh_cli/console/file_history.hpp>
InteractiveConsole console(app, "> ", std::cin, std::cout, std::cerr, {}, {},
                           std::make_unique<FileHistory>(".myapp_history"));
```
Redirecting stdout (e.g. `./app > log`) disables raw mode and falls back to
`std::getline`: the prompt is still written to the redirected output stream once
per line, while input is read line by line with no raw-mode per-key echo.
Non-TTY input (pipes, files, injected test streams) keeps the line-based
`std::getline` path unchanged — history is still recorded but arrow keys cannot
navigate.  On both input paths the prompt string is written verbatim, so include
any trailing space (the default `"> "` already does).  A custom `ITerminal` can
be installed with `console.set_terminal(...)`.
Submitted lines share one tokenizer with Tab completion and hints: separators are
spaces and tabs, `"..."` groups a span, a backslash escapes only `\"`, `\\`, a
space, or a tab, and `""` is a valid empty argument.
Completion resolves the tokens before the cursor with this same tokenizer, but the
single token containing the cursor is bounded by scanning back over spaces/tabs
only, so completing inside an unterminated quote or across a backslash-escaped
separator is best-effort.
On the raw-mode path Ctrl-C cancels the current line and prints a fresh prompt;
Ctrl-D (or `quit`/`exit`/`q`, matched case-insensitively) ends the REPL.

`run()` is re-entrant on the same console: an action may call `run()` again and
the outer loop resumes when the nested loop exits; `stop()` stops the innermost
active loop.

Failed REPL lines are rendered by an injectable error formatter
(`console.set_error_formatter(...)` or the trailing `error_fmt` constructor
argument).  It receives the full `CliError`, so it can branch on
`ErrorKind::Parse` / `ErrorKind::Runtime` and read `info()`.  The default is
`CliError::what()`, and `console.set_error_formatter({})` restores it.  Batch
examples keep using `what()` directly.

### Fuzzy matching

```cpp
// auto corrects typos (Levenshtein distance ≤ 3)
app.parse_fuzzy(argc, argv);
```

A unique close match is auto-corrected transparently.  When two or more
candidates fall within distance 3, `parse_fuzzy()` reports
`Parse Error: ambiguous command '<input>', candidates: …` instead of guessing;
an exact or alias match still wins.

### Interactive hints

```cpp
// Build a hint string showing remaining options and args
auto hint = HintBuilder::format(app, partial_input);
// e.g. "[INT:port] <src> <dst>"
```

### Aliases

```cpp
app.add_leaf("list", "List items").alias("ls").alias("show");
// "ls" and "show" also match the list command
```

### Unmatched subcommands and extra arguments

`ExtraArgsPolicy::Ignore` is the default and applies to leaves and branches
without subcommands (POSIX-style trailing operands are silently discarded).
A branch that has subcommands reports an unmatched word as an unknown command
(`Parse Error: unknown command: 'instal'; did you mean: install`) instead of
silently succeeding.  In fuzzy mode, a word with several close matches is
reported as `Parse Error: ambiguous command '<input>', candidates: …` rather
than as an unknown command.  Call `set_extra_args(...)` on the branch —
including `Ignore` — to opt out explicitly.  Explicit policies are inherited by
subcommands.

A token whose first character after `-` is a digit or `.` (e.g. `-5`, `-3.14`)
is a positional/value token, not a short option; it never triggers subcommand
descent.  A registered short option for a digit or `.` is therefore unreachable
via that form.

## API Quick Reference

`#include <pjh_cli.hpp>`

| Expression | Purpose |
|---|---|
| `App(name, version, desc)` | Root command |
| `cmd.option<Key>(long, short?)... .integer()/boolean()/str()` | Named option |
| `cmd.option<Key>(long, short?, desc, default)` | Auto-dispatch option (T → type) |
| `.count()` | Counting flag (-vvv); supports `.env()`/`.default_value()` |
| `.floating()` | Double-valued option |
| `.path()` | Filesystem path option |
| `.enum_type<E>().mapping({...})` | Enum option with string mapping |
| `.negatable()` | Support --no-xxx negation |
| `.repeatable()` | Accept multiple values (--opt a --opt b) |
| `.env("VAR")` | Environment variable fallback (CLI > env > default) |
| `.min(v)` / `.max(v)` | Numeric range validation |
| `.default_value(v)` | Manual default value |
| `cmd.arg<T, Index>(name, desc)` | Positional argument (`Index` must be contiguous from 0) |
| `cmd.add_branch(name, desc)` | Child branch subcommand |
| `cmd.add_leaf(name, desc)` | Child leaf subcommand |
| `cmd.action(fn)` | Execute callback on match |
| `cmd.enabled(pred)` | Runtime enable/disable |
| `cmd.set_visibility(v)` | `Cli` / `Repl` / `Both` / `Hidden` |
| `cmd.set_extra_args(p)` | `Ignore` (default) / `Error` / `Store`; explicit setting opts out of the unknown-command check |
| `cmd.alias(name)` | Register an alias name |
| `.required()` | Mark option/arg required |
| `.completer(fn)` | Option-value completion callback, honored by the REPL Tab handler |
| `cmd.group<Keys...>().exactly_one()` | Option group: exactly one required |
| `cmd.group<Keys...>().at_most_one()` | Option group: zero or one |
| `cmd.group<Keys...>().at_least_one()` | Option group: at least one required |
| `app.parse(argc, argv)` | Batch parse |
| `app.parse_fuzzy(argc, argv)` | Batch parse with typo correction |
| `app.run(argc, argv)` | One-shot: parse + help/version dispatch + action + exit code (`0`/`1`/`2` by `ErrorKind`) |
| `app.run_fuzzy(argc, argv)` | One-shot with typo correction; `run(argc, argv, out, err)` routes to injected streams |
| `app.run_quiet(argc, argv)` | Non-printing structured one-shot: parse + help/version + action → `AppRunResult` |
| `app.run_fuzzy_quiet(argc, argv)` | `run_quiet` with typo correction |
| `ctx.get<T, Key>()` | Get value (throws if absent) |
| `ctx.has<Key>()` | Check key exists |
| `ctx.try_get<T, Key>()` | Get → `Option<T>` (no throw) |
| `ctx.get_or<T, Key>(fallback)` | Get or return fallback (no throw) |
| `ctx.get_all<T, Key>()` | All values for repeatable option |
| `ctx.get_enum<E, Key>()` | Get enum value |
| `ctx.try_get_enum<E, Key>()` | Get enum → `Option<E>` |
| `ctx.get_or_enum<E, Key>(fallback)` | Get enum or fallback |
| `ctx.get_all_enum<E, Key>()` | All enum values for repeatable |
| `MatchedPathResolver::to_path_string(cmd)` | Matched subcommand path, e.g. `"server start"` (`cmd = ctx.matched_command()`) |
| `MatchedPathResolver::to_path_info(cmd)` | `MatchedPath{commands}` struct (`cmd = ctx.matched_command()`) |
| `ctx.matched_command()` | Deepest matched command pointer |
| `ctx.extra_args()` | Extra positional args (when policy is `Store`); parse-wide, includes tokens seen before a subcommand |
| `ctx.help_requested()` | True if --help / -h was passed; caller prints `help_text()` and exits |
| `ctx.help_text()` | Pre-formatted help string (non-empty when help requested) |
| `ctx.version_requested()` | True if --version was passed; caller prints `version_text()` and exits |
| `ctx.version_text()` | Pre-formatted version string (non-empty when version requested) |
| `HelpFormatter::format_help(cmd)` | Formatted help string |
| `HelpFormatter::format_usage(cmd)` | One-line usage string |
| `HelpFormatter::collect_help(cmd)` | Structured HelpInfo data (`options` node-local, `inherited_options` ancestors) |
| `HintBuilder::format(root, input)` | Interactive hint for partial input (includes ancestor options) |
| `list_subcommands(cmd)` | Visible subcommand names |
| `complete(cmd, prefix)` | Tab completion candidates (strings) |
| `complete_candidates(cmd, prefix)` | Tab completion candidates (struct, includes ancestor options) |
| `complete_line(root, line, cursor)` | Completion for the token under the cursor, including `.completer` values |
| `complete_line_result(root, line, cursor)` | Same, plus the matched prefix length for inline/compact value insertion |
| `complete_value_candidates(opt, prefix)` | Option-value candidates from `.completer(fn)` |
| `InteractiveConsole(root, prompt)` | REPL console |
| `std::make_unique<FileHistory>(path, max?)` | Persistent REPL history backend: one entry per line, appended on push, `max` `0` = unlimited |
| `console.run()` / `console.stop()` | Start / stop REPL loop |
| `console.set_prompt(s)` | Override prompt string |
| `console.set_terminal(t)` | Install a custom `ITerminal`; `nullptr` falls back to line-based `std::getline` (the TTY auto-probe runs only once at `run()` entry) |

### Key types

| Type | Description |
|---|---|
| `CliResult<T>` | `Result<T, CliError>` |
| `CliFailure` | `Failure<CliError>`, implicit conversion |
| `CliError` | Parse/execution error (`std::runtime_error`) |
| `LogicError` | Programming error (`std::logic_error`) |
| `fixed_string("...")` | Compile-time string for NTTP keys |
| `Visibility::Cli / Repl / Both / Hidden` | Visibility flags |
| `ExtraArgsPolicy::Ignore / Error / Store` | Extra positional arg handling; on a branch with subcommands the implicit `Ignore` default reports an unknown command |
| `GroupMode::ExactlyOne / AtMostOne / AtLeastOne` | Option group constraints |
| `HelpInfo / OptionInfo / ArgInfo / SubcommandInfo` | Structured help metadata |
| `UsageInfo / HelpDocument` | Pre-built help document |
| `HintContext / HintInfo / HintConfig` | Interactive hint structures |
| `SuggestionInfo / FuzzySuggestion` | Fuzzy match results |
| `CompletionCandidate` | Completion candidate struct |
| `KeyEvent / ITerminal / LineEditor` | Injectable raw-mode line editor (`console/line_editor.hpp`) |
| `MatchedPath` | Matched subcommand path struct |
| `MatchedPathResolver::to_path_string / to_path_info` | Convert `ctx.matched_command()` to a path string / `MatchedPath` |

## Build

```cmake
cmake -B build
cmake --build build
```

CMake options:

| Option | Default | Description |
|---|---|---|
| `PJH_CLI_BUILD_TESTS` | `ON` (top-level) | Build tests with doctest |
| `PJH_CLI_BUILD_EXAMPLES` | `OFF` | Build example programs |

Include as a submodule (hard contract: **define the `pjh_platform` target
first** — `pjh_cli` links it privately and does not fetch it as a subproject):

```cmake
add_subdirectory(path/to/pjh_platform)   # must come first (defines pjh_platform)
add_subdirectory(path/to/pjh_cli)
target_link_libraries(myapp PRIVATE pjh::cli)
```

Consume an installed package:

```cmake
find_package(pjh_cli CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE pjh::cli)
```

Both modes expose the same target name `pjh::cli`. The package config calls
`find_dependency(pjh_result 0.2.0)` and `find_dependency(pjh_platform 0.2.0)`,
so both installed packages must be discoverable when `find_package(pjh_cli)`
runs. `pjh_platform` is a static-library `PRIVATE` link dependency, so the
package config re-links it onto `pjh::cli` as `$<LINK_ONLY:pjh_platform>`; it
cannot be dropped by the consumer.

## Layering guard

`cmake/check_layering.cmake` mechanically enforces the layer DAG documented in
`codebase/ARCHITECTURE.md`: every `#include <pjh_cli/...>` in `include/pjh_cli/**`
and `src/**` must be a same-layer or downward edge. It checks direct `#include`
edges **and** their transitive closure, so a file that reaches a forbidden
subsystem through a chain of headers also fails. It scans include directives
only (no compiler, network, or extra tool), fails closed on unclassified files
and unresolved targets, and runs in well under a second:

```sh
cmake -DPJH_CLI_SOURCE_DIR="$PWD" -P cmake/check_layering.cmake
```

It is also registered as the `layering_guard` CTest test, so the standard test
command covers it:

```sh
ctest --test-dir build -R layering_guard --output-on-failure
```

There are no cross-layer exceptions: the option/command headers no longer
reach the parse storage headers, so a file that names a forbidden header
directly or reaches it through the include graph fails. A new source file
must be classified in the script's `_src_map`; a new subsystem needs a
`_known_layers` entry, a `_forbid_<layer>` row, and classifier coverage.
