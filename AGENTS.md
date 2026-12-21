# Working on jbuild

Read [the workspace guide](../.github/AGENTS.md). Keep the tool native so
that building the Jihoop compiler from its seed needs no Script runtime.
Use the pinned compiler package API for manifest parsing and diagnostics.

Keep test discovery read-only. List, selection and execution must use the
same parsed declarations. Add named cases to the catalog and prefer
explicit argv and expected results. Avoid shell evaluation and never infer
a test from an unregistered file. Keep repository policies in their plans.

Use `./bootstrap` if the executable needs rebuilding. Check the affected
catalog entries with `out/jbuild test --show GROUP/CASE` and run focused
cases plus a relevant consumer. CI runs the full suite. Do not repeat
full suites or release builds locally unless explicitly requested or
debugging a specific failure. After an authorized push, report the commit,
local results and Actions link without waiting for CI or polling it unless
explicitly asked. Document syntax changes in both README files.
