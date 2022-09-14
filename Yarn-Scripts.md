If you use `sf dev generate plugin` to generate your initial plugin, we include a number of `yarn` scripts that help with developing and releasing your plugin.

| Script | Description |
| --- | --- |
| `yarn` / `yarn install` | Install the plugin's dependencies. |
| `yarn clean` | Delete transient directories and files (such as `docs/`, `tmp/`, `*.log`). |
| `yarn clean-all` | Run `yarn clean` and remove `node_modules`. |
| `yarn clean:lib` | Delete the compiled source code (`lib/`). |
| `yarn compile` | Compile source code into `lib/`. |
| `yarn docs` | Generate documentation for your plug-in. Requires that you add a [`typedoc.json` configuration](https://typedoc.org/guides/installation/#json-configuration) which isn't included in the generated plugin. |
| `yarn format` | Prettify your source code. This script runs automatically in the husky `pre-commit` hook. |
| `yarn lint` | Lint your source code. |
| `yarn build` | Run `yarn clean`, `yarn compile` and `yarn lint`. |
| `yarn postpack` | Delete the `oclif.manifest.json`. |
| `yarn posttest` | Runs `yarn lint` after `yarn test` completes successfully. |
| `yarn prepack` | Runs `yarn build` and generates `oclif.manifest.json` file.  |
| `yarn pretest` | Compile your test files. |
| `yarn test` | Run unit tests (files that match `*.test.ts` pattern). |
| `yarn test:nuts` | Run NUT tests (files that match `*.nut.ts` pattern). |
| `yarn version` | Update README with latest commands.  |