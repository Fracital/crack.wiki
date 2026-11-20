The obfuscation engine is not implemented yet. This documents the stable plugin
surface, not current behavior.

`@sysce/crack/esbuild` is an esbuild plugin that runs crack after the build, over
the output directory.

```js
import crack from '@sysce/crack/esbuild';
import { build } from 'esbuild';

await build({
	entryPoints: ['src/index.ts'],
	bundle: true,
	outdir: 'dist',
	plugins: [crack()],
});
```

The default export is `crack(options?): esbuild.Plugin`. It runs in the build's
end phase, over `outdir` (or the directory of `outfile`). If any file fails, the
build fails: crack fails closed and writes no partial output for a failing file.

## Options

Pass the [[Node API|Node-API]] options object to override what the plugin infers.
It infers `dirs` from the build output, so you usually set only the per-site data
files:

```js
plugins: [crack({ config: 'crack.toml' })];
```

```js
plugins: [crack({ names: 'crack.names.json', canary: 'canary-list.json' })];
```

See [[Configuration]] for the config file.

## Run once

crack is not idempotent. The plugin runs once per build, at the end. Do not add
it twice, and in watch mode confirm each rebuild writes a fresh output directory
rather than reprocessing one crack already rewrote.

## Source maps

By default crack writes no map and strips `sourceMappingURL` comments from the
chunks it processes. If esbuild is set to emit maps, those bundler maps point at
pre-obfuscation source and crack keeps them out of the served output. For a
private debug map, pass `sourcemap` in the plugin options to write it outside the
build. See [[Source maps|Source-maps]].
