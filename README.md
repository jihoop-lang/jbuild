# jbuild

> **Archived.** Build [Jihoop from main](https://github.com/jihoop-lang/jihoop)
> and use `jihoop build`, `jihoop test` and `jihoop ci`.
> See [builds and CI](https://github.com/jihoop-lang/jihoop/blob/main/docs/tasks.md) and
> [writing tests](https://github.com/jihoop-lang/jihoop/blob/main/docs/testing.md) to move your project.
> The instructions below describe the last standalone version.

[Manual](https://jihoop-lang.github.io/jbuild/) · [한국어](README.ko.md) · [The Jihoop Project](https://jihoop-lang.github.io/)

Build and run [Jihoop](https://github.com/jihoop-lang/jihoop) and
[Jihoop Script](https://github.com/jihoop-lang/jihoop-script) projects.
Read the tests, then run one case, a group or the entire suite.

```sh
jbuild test --groups
jbuild test --list
jbuild test --show catalog/single
jbuild test catalog/single
jbuild test catalog
jbuild test
jbuild test --all
```

These examples use [jbuild's own plan](build.jbuild). Browsing the catalog
only reads declarations. It works before a build and never runs scripts,
fetches dependencies or creates output directories.

## Get the first binary

On Apple Silicon macOS and Windows x64, extract the matching [release](https://github.com/jihoop-lang/jbuild/releases) and add its `bin` directory to `PATH`. Install Jihoop as well for native builds.

Start with two sibling checkouts on Linux x86-64 or AArch64 with Git, gzip
and common shell utilities. Keep the Git history for the locked sources.

```sh
git clone https://github.com/jihoop-lang/jihoop.git
git clone https://github.com/jihoop-lang/jbuild.git
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PWD/jihoop/out:$PATH"
jbuild --version
jbuild -C jbuild test --list
```

[bootstrap](bootstrap) uses the native seed in the sibling Jihoop checkout.
The [GitHub Action](action.yml) pins Jihoop 0.19.0 with module signatures
and the shared native process, thread and terminal APIs.
It also provides Jihoop Script 0.5.0. Use `check_image` from
`@std/testing.jhps` to check Linux, macOS, Windows and WASI binaries.
The package API has its own pin in `jihoop.lock`.
To select an installed compiler, set `JIHOOP` to its absolute path.
The first build fetches the source pinned in [jihoop.lock](jihoop.lock)
from the local history when available. Building jbuild and the Jihoop
compiler requires no Script runtime.

Use a current Jihoop Script for Script projects and jbuild's integration
tests. From the parent of the two checkouts you can run

```sh
git clone https://github.com/jihoop-lang/jihoop-script.git
jbuild -C jihoop-script build
export PATH="$PWD/jihoop-script/out:$PATH"
jbuild -C jbuild test
```

With jpm and Jihoop installed, `jpm install ./jbuild` installs a checkout.
See [the workspace guide](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.md)
for the full local build and the prerequisites for optional groups.

## Add a first test

Keep the package name, entry point and dependencies in `jihoop.jihoop`.
A regular package needs no additional build configuration.

```sh
jihoop init hello
cd hello
jbuild check
jbuild build
jbuild run
```

Save this as `build.jbuild` beside the manifest.

```text
group greeting "Command-line greetings" {
    test hello "Print the default greeting on one line" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

`jbuild test --list` reports the ID `greeting/hello`, description and
file location. `jbuild test --show greeting/hello` displays the assertion.
`jbuild test greeting/hello` builds the program once and runs it.

For a larger suite put related groups in a file such as
[tests/tables.jtest](tests/tables.jtest) and register it explicitly.

```text
include "tests/tables.jtest"
```

An included file contains groups. There is no implicit scan of `tests/`.
Give cases stable IDs and describe the behavior a person should see.
Use letters, digits, underscores and hyphens in IDs, starting with an ASCII
letter or underscore. Descriptions can use any language.

## A Script example with a table

In a second project, set the entry in `jihoop.jihoop`.

```text
package "words" {
    entry "words.jhps"
}
```

Save `println(join(args, "|"))` in `words.jhps`. The following
`build.jbuild` gives each row a separately selectable ID.

```text
group arguments "Preserve word boundaries" {
    each { run "${source}" args expect }
    case spaces "Keep spaces in a single word" "한 글" "two" stdout "한 글|two\n"
    case empty  "Keep an empty middle argument" "a" "" "b" stdout "a||b\n"
}
```

```sh
jbuild run -- "한 글" two
jbuild test --show arguments/empty
jbuild test arguments/empty
jbuild test arguments
```

The first string after the description is `${source}`. It can be a path,
a value or a program. `args` appends the remaining arguments literally.
`write "${tmp}/input" source` writes the first string unchanged. `expect`
applies the row's input and expectations to that command. A row defaults
to exit 0 and **empty stdout and stderr**.

## Find and select tests

| Command | Scope |
| --- | --- |
| `jbuild test --groups` | Group descriptions, counts, matrices and optional groups |
| `jbuild test --list [GROUP]` | IDs, descriptions and locations, including optional tests |
| `jbuild test --show GROUP/ID` | Prerequisites, setup, shared commands and the selected case |
| `jbuild test --list --filter byte` | Search IDs and descriptions, ignoring ASCII case |
| `jbuild test --json` | JSON catalog with table inputs and expectations |
| `jbuild test GROUP GROUP/ID` | Union of exact names, once each, in declaration order |
| `jbuild test` | Regular groups |
| `jbuild test --all` | Every group, including those marked `optional` |

Use `--filter TEXT` to narrow a list or a run and `-v` to show captured
output from passing commands. An unknown ID rejects the entire selection
before execution. A failure reports the command, expected and actual
result, and source location. The runner continues and lists the failed IDs
at the end. Any failure gives a nonzero exit status.

In a workspace, put declarations such as `member shell "../jsh"` in the
parent plan. Append `optional` to omit a checkout when absent. From the
Jihoop Project root, jbuild reads `.github/build.jbuild`. Use
`jbuild test jsh`, `jbuild test jsh:terminal/editing` or
`jbuild test :cross` to select a repository, one case or a group across
repositories. `jbuild -C jsh test terminal/editing` also works.

## Writing checks

```text
fixture clean {
    cwd "${tmp}"
    clearenv
    env "PATH" "/usr/bin:/bin"
}

group streams "Process contracts" {
    before { use clean }
    test echo "Copy arbitrary bytes without truncation" {
        exec "cat" stdin "a\0b" stdout "a\0b" stderr "" timeout 5
    }
    test missing "Report the missing file" {
        exec "cat" "missing" status 1 diagnostic "missing"
    }
}
```

- `run` builds and invokes the project. `exec` takes an executable and
  separate arguments. Neither invokes a shell implicitly. Commands run in
  the project root unless `cwd` changes it. `env`, `unset`, `clearenv` and
  `cwd` affect later steps in the same case. `write` creates a new file.
- A regular command expects status 0. Unspecified streams are unrestricted.
  `stdout` and `stderr` compare bytes exactly. `contains` checks stdout and
  `diagnostic` checks stderr for a substring. `timeout` is in seconds.
  Test stdin defaults to empty. Captured streams have a 16 MiB limit each.
- `before` runs before **each case**. `fixture` and `use` share setup.
  `matrix "-O0" "-O3"` at the start of a group repeats each case with
  a fresh `${tmp}` and `${variant}`. A case passes only if all variants pass.
- `native "tests/unit.jhp" "unicode" "-O3"` imports and calls
  `pub fn unicode() -> i64`. The last argument defaults to `-O0`.
  `script "assert(2 + 2 == 4)"` runs inline Jihoop Script.
  `prelude` shares imports or helper definitions between Script steps.
  Keep reusable code in `testing/` and assertions close to their names.
- Use double quotes for escapes, backticks for literal text or three double
  quotes for a raw block containing backticks. With delimiters on their
  own lines, the closing indentation sets the margin. Use `//` for comments.

## Builds and targets

`jbuild check` checks the manifest entry without running a build target
or the program. You can also check one file, even without a manifest.
Try `jbuild check --offline demo.jhp` or `jbuild check words.jhps`.
Use `--target wasm32` to check for the browser. For Jihoop files, add
`--lib` for a library, `--goals` to see the goal before each proof step
or `--ko` to get Korean hints for common errors.

`jbuild build` uses the manifest entry at `-O0` for development and `jbuild run -- ARG ...`
starts the result in the caller's directory. The extension selects the
compiler. Try `jbuild build file.jhp -o out/demo`, `jbuild run file.jhps -- ARG`,
`jbuild build --target wasm32` or `jbuild build --offline -O0`. Explicit
files and compiler flags go directly to the selected compiler. Without
`-o`, a standalone file builds to `out/NAME` or `out/NAME.wasm`.

Override `build` for a special project and list named targets with
`jbuild build --list`. Use `program "out/NAME"` to set a custom executable.
For example, run the target below with `jbuild run report -- "two words"`.

```text
target report "Run the local report generator" {
    needs build
    exec "${script}" "report.jhps" "${bin}" args
}
```

`needs NAME` runs a target once per project invocation. `args` forwards
arguments after `--`. The compiler lookup checks `JIHOOP` and
`JIHOOP_SCRIPT`, then nearby sibling builds and `PATH`. A project that
requires the exact Jihoop revision in a nested manifest can declare
`toolchain "compiler"`. The lock supplies `${core}`. Unless you set `JIHOOP`,
jbuild builds `${jihoop}` with the seed on Linux or the installed compiler
on macOS and Windows. A direct native `check`, `build` or `run` uses
`${core}/lib` even with a compiler override, unless you set `JIHOOP_LIB`.
`--offline` also applies to the toolchain dependency.

In paths, arguments and environment values, use `${root}`, `${bin}`,
`${tmp}` (one case), `${work}` (one project invocation), `${variant}`,
`${source}`, `${jihoop}`, `${script}`, `${self}`, `${arch}` and `${path}`.
`${target}` is the full host name (for example `aarch64-macos`).
`${arch}` is the source suffix (`x86_64`, `aarch64`, `macos` or `windows`).
`${exe}` and `${pathsep}` expand to `.exe` and `;` on Windows, and to the
empty string and `:` elsewhere. `${bin}` already includes any extension.

`$$` means a literal dollar. File contents, stdin, expected streams and
Script bodies are literal. Helpers can read `JBUILD`, `JBUILD_ROOT` and
`JBUILD_TMP`. Temporary files are removed after the run. Tests can run
arbitrary local commands, so review unfamiliar plans with `--show` first.

## Install a program or publish a release

`jpm install NAME --source` asks jbuild to stage one optimized program for
the host. To inspect the same files in a fresh directory, run
`jbuild stage --dest files` at the project root. Both paths use `-O3`.
They leave `out/` alone and skip `build.jbuild`, test plans and test
manifests. Keep development dependencies in a separate manifest such as
`testing/jihoop.jihoop`. The compiler resolves the program's own dependencies
using its lock. Add `--offline` to require cached dependencies.

The default installation contains `bin/NAME` (`bin/NAME.exe` on Windows)
and `package.jbuild`.
For runtime files, add a data-only `release.jbuild`. For example, jterm ships
the fonts from the same gui revision it compiles against.

```text
tree "@gui/assets" "assets"
```

- `copy "registry.jpm" "bin/registry.jpm"` copies one regular file.
  `tree` copies a directory. A source starts at the project root or at a
  named dependency with `@alias/`. Destinations start at the installation
  root. Trees may share directories. Links and file collisions are rejected.
- `manifest "compiler"` selects a nested manifest. `version_file "bootstrap/VERSION"`
  reads the package version from one line. `stdlib "@jihoop/lib"` selects
  the compiler's pinned standard library. `library "libmath"` reserves
  `lib/libmath` for a link to the library managed by jpm.
- `--name NAME` changes the installed command. `--entry FILE` can select a
  standalone program and skips the main entry's resources when it differs.
  Staging finds compilers via `JIHOOP`, `JIHOOP_SCRIPT` or `PATH`.

Only a version tag in GitHub Actions can run `jbuild release` (also
`jbuild build --release`). The tag must be `v` followed by the package
version and the checkout must match the event commit. The
[release workflow](.github/workflows/release.yml) uses the
[action](action.yml) with `release: 'true'`. It skips the Script test
runtime and builds the same entry for Linux x86-64 and AArch64.
With jbuild 0.2.0, add either or both of the following lines to
`release.jbuild` for the additional hosts your project supports.

```text
target "aarch64-macos"
target "x86_64-windows"
```

The action checks the receipt, executable format and `.sha256` for every
`out/release/NAME-COMMIT-TARGET.tar.gz` before publishing to GitHub Releases.
The Linux targets are `x86_64-linux` and `aarch64-linux`. Run
`jbuild test stage/checksum` to verify the checksum on a small fixture.
`stage --target` is reserved for installers built in GitHub Actions.

[Apache-2.0](LICENSE)
