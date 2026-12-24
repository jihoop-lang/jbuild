# Bootstrap jbuild and select a test

Start in an empty directory on x86-64 or AArch64 Linux with Git, gzip and shell utilities. Keep both repositories side by side.

```sh
git clone https://github.com/jihoop-lang/jihoop.git
git clone https://github.com/jihoop-lang/jbuild.git
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PWD/jihoop/out:$PATH"
jbuild --version
jbuild -C jbuild test --list
```

On Apple Silicon macOS and Windows x64, extract the matching [release](https://github.com/jihoop-lang/jbuild/releases) and add its `bin` directory to `PATH`. Install Jihoop as well for native builds.

Inspect `jbuild -C jbuild test --show catalog/single`. With Jihoop Script installed, run `jbuild -C jbuild test catalog/single`. Only the selected case should run. Use `--groups` to see the larger plan.

[Troubleshooting](troubleshooting.md)
