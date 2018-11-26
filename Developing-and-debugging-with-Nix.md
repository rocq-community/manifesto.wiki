The `default.nix` file generated from
[`templates/`](https://github.com/coq-community/manifesto/tree/master/templates)
is not only useful to setup Continuous Integration, it may also be used locally
for developing or debugging.

## Developing

An alternative to running `opam install --deps-only .` is to use `nix-shell`.
Given that the template `default.nix` does not propose a default value for the
argument `coq-version-or-url`, it is the user who must provide it. Running the
following command will drop into a shell where Coq 8.9 and all the other
dependencies of the project will be in `PATH`:

```shell
nix-shell --argstr coq-version-or-url "8.9" --arg shell true
```

(You may use autocomplete to help rediscover the exact name of the
`coq-version-or-url` argument.)

Similarly, this is the way to test the project with the current development version:

```shell
nix-shell --argstr coq-version-or-url https://github.com/coq/coq/tarball/master --arg shell true
```

## Debugging

Let say your project does not build with the latest development version of Coq and
you think it is a regression. To determine which commit broke your project, you may
run a bisect script *without rebuilding Coq*. Start by creating a bisect script like
the following:

```shell
#!/bin/sh

nix-build -E "import (fetchTarball https://github.com/coq-community/my-project/tarball/master) { coq-version-or-url = \"https://github.com/coq/coq/tarball/$(git rev-parse HEAD)\"; }"
```

Then use it to run a bisect on the Coq master branch:

```shell
git clone https://github.com/coq/coq
cd coq
git bisect start
git bisect bad
git bisect good HEAD~100
git bisect run /path/to/bisect/script.sh
```