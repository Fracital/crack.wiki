The obfuscation engine is not implemented yet. This documents the stable
integration, not current behavior.

There is no crack plugin for Vite. Run crack over the output directory after
`vite build`, either from a Node script or as a CLI step. Both run crack once,
after the full build, over the finished `dist`.

## Node script

```js
// scripts/protect.mjs
import { obfuscate } from '@sysce/crack';
import { build } from 'vite';

await build(); // writes dist/
await obfuscate({ dirs: ['dist'] }); // rewrites dist/ in place
```

```sh
node scripts/protect.mjs
```

Pass per-site data files through the options:

```js
await obfuscate({ dirs: ['dist'], config: 'crack.toml' });
```

See [[Node API|Node-API]] for the options and the `Report`.

## CLI step

Keep `vite build` as its own step and run the binary after it:

```json
{
	"scripts": {
		"build": "vite build && crack -c crack.toml dist"
	}
}
```

See [[CLI]] for the flags and [[Configuration]] for the config file.

## Run once

crack is not idempotent, so run it after the full build, not inside a Vite
plugin hook that could fire on each rebuild. In a watch or dev flow, keep crack
to the production build step.

## Source maps

If Vite emits source maps, they point at pre-obfuscation source. crack writes no
map by default and strips `sourceMappingURL` comments from the chunks it
processes, keeping those bundler maps out of the served output. For a private
debug map, pass `sourcemap` (Node) or `--sourcemap` (CLI) to write it outside the
build. See [[Source maps|Source-maps]].
