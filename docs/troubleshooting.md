# Troubleshooting

## A new test is missing

Register a group file with `include "tests/topic.jtest"` in `build.jbuild`. Run `jbuild test --list` from that project and copy the exact group and case ID.

## The wrong compiler runs

Set `JIHOOP` to an absolute compiler path. Keep the history of the sibling Jihoop checkout available to resolve the package revision in `jihoop.lock`.

[Bootstrap jbuild and select a test](start.md) · [Reference](https://github.com/jihoop-lang/jbuild/blob/main/README.md)
