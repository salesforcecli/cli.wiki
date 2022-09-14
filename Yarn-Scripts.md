The generated plugin comes with a number of `yarn` scripts that help with developing and releasing your plugin

| Script | Description |
| --- | --- |
| `yarn` / `yarn install` | Install the plug-in's dependencies. |
| `yarn clean` | Deletes transient directories and files (e.g. `docs/`, `tmp/`, `*.log`). |
| `yarn clean-all` | Runs `yarn clean` and removes `node_modules`. |
| `yarn clean:lib` | Deletes the compiled source code (`lib/`). |
| `yarn compile` | Complies source code into `lib/`. |
| `yarn docs` | Generate documentation for your plug-in. Requires that you add a [`typedoc.json` configuration](https://typedoc.org/guides/installation/#json-configuration) which is not included in the generated plug-in. |
| `yarn format` | Prettify your source code. This runs automatically in the husky `pre-commit` hook. |
| `yarn lint` | Lint your source code. |
| `yarn build` | Runs `yarn clean`, `yarn compile` and `yarn lint`. |
| `yarn postpack` | Deletes the `oclif.manifest.json`. This will be run automatically during the release if you use our release config. |
| `yarn posttest` | Runs `yarn lint` after `yarn test` completes successfully. |
| `yarn prepack` | Runs `yarn build` and generates `oclif.manifest.json` file. This will be run automatically during the release if you use our release config. |
| `yarn pretest` | Compiles your test files. |
| `yarn test` | Runs unit tests (files that match `*.test.ts` pattern). |
| `yarn test:nuts` | Runs NUT tests (files that match `*.nut.ts` pattern). |
| `yarn version` | Updates README with latest commands. This will be run automatically during the release if you use our release config. |