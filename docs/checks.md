# Fixtures, commands and assertions

## Compare two commands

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

## Arguments and results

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
