# Find and select tests

## Command reference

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

## Workspaces

In a workspace, put declarations such as `member shell "../jsh"` in the
parent plan. Append `optional` to omit a checkout when absent. From the
Jihoop Project root, jbuild reads `.github/build.jbuild`. Use
`jbuild test jsh`, `jbuild test jsh:terminal/editing` or
`jbuild test :cross` to select a repository, one case or a group across
repositories. `jbuild -C jsh test terminal/editing` also works.
