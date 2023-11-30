If you generated your plugin using `sf dev generate` prior to November 2023, then your plugin is written with CommonJS modules. After that point, `sf dev generate` started generating plugins using ESM modules. 

CommonJS based plugins will continue to be supported in `sf` but the general trend of the Node ecosystem is moving towards ESM, so we recommend that you eventually migrate your plugin so that you can continue using the latest and greatest.

## Two Benefits and a Caveat
There are two main benefits to using ESM
1. Dependencies imports are more efficient, which means command executions will be faster.
2. You can continue to use the latest versions of dependencies that have migrated to ESM. For instance, `chalk`, `got`, and `inquirer` have all migrated to ESM. You can continue to use these in CommonJS but it requires that you change your imports of those to dynamic imports (e.g. `await import('chalk')`), which can't be done as a top-level import. Migrating ESM allows you to stay on the latest without the inconvenience of dynamic imports. 

There is one important caveat to note: at the present moment linked ESM plugins are not auto-compiled at runtime. This is a limitation with the current state of ESM and Node. We expect that in the future, we'll be able to support this again but in the meantime, you'll need to either run `yarn compile` on your plugin before linking it. Or, if you are actively developing a plugin, open a separate terminal to your plugin directory and run `yarn tsc -w` so that changes are immediately compiled as you save them.


## Migrate to ESM

### Add `type: "module"` to package.json

This tells node what kind of modules your plugin is using. Without this, node will assume your plugin is CommonJS.

### Update `tsconfig.json`

Your `tsconfig.json` should now extend either `@salesforce/dev-config/tsconfig-esm` or `@salesforce/dev-config/tsconfig-strict-esm`

Likewise, `test/tsconfig.json` should now extend `@salesforce/dev-config/tsconfig-test-esm` or `@salesforce/dev-config/tsconfig-test-strict-esm`

### Update `bin` scripts

Replace the contents of the `bin` directory with these: https://github.com/oclif/hello-world-esm/tree/main/bin
 
### Add `.js` extension to all file imports

In ESM all local imports must have the `.js` extension. For example:

before:
```typescript
import { utils } from '../utils'
```

after:
```typescript
import { utils } from '../utils.js'
```

If you're importing from an `index` file, then you'll have to include `index` too:

before:

```typescript
import { utils } from '../utils'
```

after:
```typescript
import { utils } from '../utils/index.js'
```

### Replace `require` with `import`

ESM does not have a `require` so you'll need to replace those with `import`. If you absolutely need `require` (perhaps you need `require.resolve`) then you can create it like this:

```typescript
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
```

### No more `import *`

Replace `import *` with `import`. For instance:

before:
```typescript
import * as fs from 'node:fs'
import * as chalk from 'chalk';
import * as utils from '../utils';
```

after:
```typescript
import fs from 'node:fs'
import chalk from 'chalk';
import utils from '../utils.js';
```

### Replace `__dirname` and `__filename`

This is most often found wherever you're instantiating `Messages`. This is how it should now be done:

```typescript
import { dirname } from 'node:path';
import { fileURLToPath } from 'node:url';

Messages.importMessagesDirectory(dirname(fileURLToPath(import.meta.url)));
const messages = Messages.loadMessages('my-plugin', 'my-command');
```

`__filename` and simply be replaced with `fileURLToPath(import.meta.url)`

### Update `src/index.ts`

If you used the generator then you're `src/index.ts` probably looks like this:
```typescript
export = {}
```

You just need to change it to the following:
```typescript
export default {}
```

### Use `.cjs` for `.js` config files.

Config files like `commitlint.config.js` should be renamed to `commitlint.config.cjs` or migrated to ESM.

### Tests

#### Update `.mocharc.json`

Add the following so that mocha can run ESM,

```json
{
  "node-option": ["loader=ts-node/esm"]
}
```

#### Make imports stubbable

The `sinon` library can only stub ESM if **the imports in the source code must match the imports used in the tests**. 

For instance, if you would like to stub `writeFileSync` from `fs`, then you will to ensure that the source file and test file are importing the `fs` module in the exact same way. 

The first example is not stubbable because the source file uses a deconstructed import but the test file does not. The second example fixes this by using the same `import fs from 'node:fs'` in both files.


❌ Not stubbable
```typescript
// src/util.ts
import { writeFileSync } from 'node:fs';

export function doStuff() {
  return writeFileSync('stuff.txt', 'hello world')
}

// test/util.test.ts
import fs from 'node:fs'
stub(fs, 'writeFileSync')
```

✅  Stubbable
```typescript
// src/util.ts
import fs from 'node:fs';

export function doStuff() {
  return fs.writeFileSync('stuff.txt', 'hello world')
}

// test/util.test.ts
import fs from 'node:fs'
stub(fs, 'writeFileSync')
```