# Working on jbuild

Read [the workspace guide](../.github/AGENTS.md). Keep the tool native so
that building the Jihoop compiler from its seed needs no Script runtime.
Use the pinned compiler package API for manifest parsing and diagnostics.

Keep test discovery read-only. List, selection and execution must use the
same parsed declarations. Add named cases to the catalog and prefer
explicit argv and expected results. Avoid shell evaluation and never infer
a test from an unregistered file. Keep repository policies in their plans.

From this directory run `./bootstrap` to build the first executable.
Run `out/jbuild test --list`, `out/jbuild test` and a consumer's selected
case. From the workspace root use `jbuild/out/jbuild build` and
`jbuild/out/jbuild test` to exercise the projects together. Document any
syntax change in both README files.
