# jbuild

Build Jihoop projects, inspect the test plan and run a single case by name.

- [Install jbuild](start.md)
- [Examples](#examples)

## Guides

- [Build targets](targets.md) ![](@/jihoop/computer.svg) Start with a manifest, then add a named target with its own arguments.
- [Write tests](tests.md) ![](@/jihoop/typewriter.svg) Describe observable results and give each row of a table a stable ID.
- [Select a case](catalog.md) ![](@/jihoop/review.svg) List the groups, inspect one case and run a matching subset.

## Examples

Use the jbuild checkout for the catalog commands. The greeting test goes in a fresh hello project.

### Browse tests

```sh
jbuild test --groups
jbuild test --list catalog
jbuild test --show catalog/single
```

These commands only read the declarations. [Select a case →](catalog.md)

### Write a test

```text
group greeting "Greetings" {
    test hello "Print one line" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

Save this as `build.jbuild` beside the manifest. [Write tests →](tests.md)

### Run one case

```sh
jbuild test --show greeting/hello
jbuild test greeting/hello
```

Check the expected output before running the command. [Write tests →](tests.md)

## Resources

- [Test syntax](checks.md) Use fixtures, timeouts, matrices and exact output checks.
- [Packaging](install.md) Stage a program with its runtime files.
- [Troubleshooting](troubleshooting.md) Locate missing tests or choose a compiler.
- [Folio](https://jihoop-lang.github.io/folio/) Publish a bilingual manual for your project.
- [GitHub ↗](https://github.com/jihoop-lang/jbuild) Browse the jbuild source, examples and test plan.
