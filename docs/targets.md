# Build, run and define targets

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

## Named targets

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

## Variables and paths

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
