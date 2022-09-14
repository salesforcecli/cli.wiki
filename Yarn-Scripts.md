The generated plugin comes with a number of `yarn` scripts that help with developing and releasing your plugin

| Script | Description |
| --- | --- |
| `yarn` / `yarn install` | Install the plug-in's dependencies |
| `yarn clean` | deletes transient directories and files (e.g. `docs/`, `tmp/`, `*.log`) |
| `yarn clean-all` | runs `yarn clean` and removes `node_modules` |
| `yarn clean:lib` | deletes the compiled source code (`lib/`) |
| `yarn compile` | complies source code into `lib/` |
| `yarn docs` | generate documentation for your plug-in. Requires that you add a [`typedoc.json` configuration](https://typedoc.org/guides/installation/#json-configuration) which is not included in the generated plug-in |
| `yarn format` | prettify your source code |
| `yarn lint` | lint your source code |
| `yarn build` | runs `yarn clean`, `yarn compile` and `yarn lint` |
| `yarn postpack` | deletes the `oclif.manifest.json`. This will be run automatically during the release if you use our release config |
| `yarn posttest` | runs `yarn lint` after `yarn test` completes successfully |
| `yarn prepack` | runs `yarn build` and generates `oclif.manifest.json` file. This will be run automatically during the release if you use our release config |
| `yarn pretest` | compiles your test files |
| `yarn test` | runs unit tests |
| `yarn test:nuts` | runs NUT tests |
| `yarn version` | updates README with latest commands. This will be run automatically during the release if you use our release config |