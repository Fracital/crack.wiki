estrogen is a post-build web obfuscator. It takes a directory a bundler already
produced and rewrites the JS, HTML and SVG in place: string and template
literals into an encrypted per-file pool, proxy and store names into per-build
substitutes, and embedded wasm names to match. It leaves no sensitive plaintext
from the canary list, and it does not change what the code does.

It is written in Rust on [OXC](https://oxc.rs) and published to npm as
`@sysce/estrogen`. The binary is `estrogen`.

**estrogen raises the cost of reading a build. It does not make the build secret.**
A decoder key ships in each file, and anyone with devtools can run the code. See
[[Security and limits|Security-and-limits]].

The obfuscation engine is not implemented yet. This wiki documents the stable
public surface, not current behavior.

## Pages

- [[Install]]: the npm package and the per-target binaries.
- [[CLI]]: every flag, exit codes, the fail-closed rule.
- [[Node API|Node-API]]: `obfuscate()`, the esbuild and rsbuild plugins, the
  options object, the `Report` shape.
- [[Rust API|Rust-API]]: the `estrogen-core` public surface.
- [[Configuration]]: the TOML config file.
- [[esbuild]], [[rsbuild]], [[Vite]]: wiring estrogen into a build.
- [[Source maps|Source-maps]]: the default-off behavior and the edge backstop.
- [[Security and limits|Security-and-limits]]: what estrogen does and does not do.
- [[Contributing]]: build from source, run tests, the milestone approach.
