# Write tests with stable IDs

## Test a native project

Keep the package name, entry point and dependencies in `jihoop.jihoop`.
A regular package needs no additional build configuration.

```sh
jihoop init hello
cd hello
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
[tests/tables.jtest](../tests/tables.jtest) and register it explicitly.

```text
include "tests/tables.jtest"
```

An included file contains groups. There is no implicit scan of `tests/`.
Give cases stable IDs and describe the behavior a person should see.
Use letters, digits, underscores and hyphens in IDs, starting with an ASCII
letter or underscore. Descriptions can use any language.

## Use a table with Script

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
