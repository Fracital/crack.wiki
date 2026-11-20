## Install

```sh
npm i -D @sysce/estrogen
```

estrogen is build tooling, so it goes in `devDependencies`.

The `@sysce/estrogen` package is a thin launcher. It pulls the matching native
binary for your platform as an optional dependency and runs it. You do not
download or build anything yourself.

## Targets

One binary package per target, gated by `os` and `cpu` so only the matching one
installs:

- `@sysce/estrogen-linux-x64`
- `@sysce/estrogen-linux-arm64`
- `@sysce/estrogen-darwin-x64`
- `@sysce/estrogen-darwin-arm64`
- `@sysce/estrogen-win32-x64`

If none matches your platform, install fails and estrogen does not run there.
Windows arm64 and other targets are an open question in the handoff, not yet
built.

## Run it

```sh
npx estrogen dist
```

The `estrogen` binary is on the package `bin`, so `npx estrogen` and an npm script
both resolve it. See [[CLI]] for the flags and [[Integration|esbuild]] for
wiring it into a build.

## Version

estrogen is at `0.1.0`. The obfuscation engine is not implemented yet, so an
installed `0.1.x` documents and reserves the surface; it does not yet rewrite a
build. Check the installed version with `estrogen --version`.
