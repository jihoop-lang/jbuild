# Stage a program for installation

`jpm install NAME --source` asks jbuild to stage one optimized program for
the host. To inspect the same files in a fresh directory, run
`jbuild stage --dest files` at the project root. Both paths use `-O3`.
They leave `out/` alone and skip `build.jbuild`, test plans and test
manifests. Keep development dependencies in a separate manifest such as
`testing/jihoop.jihoop`. The compiler resolves the program's own dependencies
using its lock. Add `--offline` to require cached dependencies.

## Bundle runtime files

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

## Release tags

Only a version tag in GitHub Actions can run `jbuild release` (also
`jbuild build --release`). The tag must be `v` followed by the package
version and the checkout must match the event commit. The
[release workflow](../.github/workflows/release.yml) uses the
[action](../action.yml) with `release: 'true'`. It skips the Script test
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

[Apache-2.0](../LICENSE)
