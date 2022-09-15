_THIS DOCUMENT IS IN PROGRESS AND DEFINITELY NOT READY FOR PRIMETIME_

This section provides reference information for customizing your plugin.  

# Generate Stuff

We provide a number of commands in the [plugin-dev](https://github.com/salesforcecli/plugin-dev) plugin to generate your own plugin, commands, flags, and more.  See the [Get Started](Get-Started-And-Create-Your-First-Plug-In#generate-a-plug-in-and-run-the-hello-world-command) section for some example. 

First install the plugin:

```
sf plugins install @salesforce/plugin-dev
```

Here's the full list of commands:

* `sf dev generate plugin`: Generate the files for a plugin. Includes a sample `hello world` command.
* `sf dev generate command`: Generate the initial files for a new command. 
* `sf dev generate flag`:  Update existing command files with code for a new flag. 
* `sf dev generate hook`: Generate the initial files for a hook into a core Salesforce CLI command. 
* `sf dev generate library`: Generate initial files for a library that multiple CLI commands can call. 

Run a command with `--help` to see more information.

# Yarn Scripts

If you use `sf dev generate plugin` to generate your initial plugin, we include a number of [`yarn`](https://www.npmjs.com/package/yarn) scripts that help with developing and releasing your plugin.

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
# Use Libraries

We encourage plugin developers to use existing npm libraries that already have the functionality you need; there's no reason to reinvent the wheel.

## Salesforce Libraries

Salesforce owns and maintains these npm libraries to implement common and useful functionality in your plugin.

[@salesforce/core](https://github.com/forcedotcom/sfdx-core)

* `AuthInfo`, `Org`, and `Connection` classes to interact with Salesforce orgs.
* `Messages` class to work with messages in Markdown, JSON, or JavaScript.
* `ConfigFile` class to work with configuration files.
* `SfError` class to throw errors from your plugin.
* `SfProject` class to work with Salesforce project directories.
* `testSetup` utility to write unit tests.
* See [API docs](https://forcedotcom.github.io/sfdx-core/) for details.

[@salesforce/sf-plugins-core](https://github.com/salesforcecli/sf-plugins-core)

* `SfCommand` class, the base class for every `sf` command.
* Salesforce specific command flags, such as `salesforceId`, `requiredOrg`, `requiredHub`, and `optionalOrg`.
* See [API Docs](https://salesforcecli.github.io/sf-plugins-core/) for details.

[@salesforce/kit](https://forcedotcom.github.io/kit/)

* A collection of commonly needed utilities. It includes high level support for parsing and working with JSON data, interacting with environment variables, a minimal lodash replacement, and support for common design patterns. 
* See [API docs](https://forcedotcom.github.io/kit/) for details.

[@salesforce/source-deploy-retrieve](https://github.com/forcedotcom/source-deploy-retrieve)

* Functionality for working with Salesforce metadata. 
* See [API docs](https://forcedotcom.github.io/source-deploy-retrieve/) for details.

[@salesforce/ts-types](https://github.com/forcedotcom/ts-types)

* A collection of commonly used types and type-narrowing convenience functions for writing concise type guards. 
* See [API docs](https://forcedotcom.github.io/sfdx-dev-packages/ts-types/) for details.

[@salesforce/cli-plugins-testkit](https://github.com/salesforcecli/cli-plugins-testkit)

* Testing library that provides utilities to write NUTs (non-unit-tests), such as integration, smoke, and e2e style testing. For example, you could write tests to ensure your plugin commands execute properly using an isolated Salesforce project, scratch org, and different Salesforce CLI executables
* See [docs](https://github.com/salesforcecli/cli-plugins-testkit#readme) and [examples](https://github.com/salesforcecli/cli-plugins-testkit/blob/main/SAMPLES.md) for details.

[@salesforce/ts-sinon](https://github.com/forcedotcom/ts-sinon)

* Library for creating test stubs with [sinon](https://sinonjs.org/). 

[@oclif/core](https://github.com/oclif/core)

* The underlying framework of the entire Salesforce CLI and all its plugins. 
* You don’t need to know much about this library in order to develop your plugin. But in case you're curious, here are the [docs](https://oclif.io/).

## Third-Party Libraries

We encourage you to use libraries written by other developers in the npm community. Be sure, however, that you do your due diligence to ensure that you're using libraries that are well-maintained by trustworthy developers.

Here are a few libraries that we recommend:

* [got](https://www.npmjs.com/package/got) to make HTTP requests.
* [graceful-fs](https://www.npmjs.com/package/graceful-fs) for resilient file system operations.
* [chalk](https://www.npmjs.com/package/chalk) to colorize output.
* [open](https://www.npmjs.com/package/open) to open URLs in a web browser.
* [change-case](https://www.npmjs.com/package/change-case) to convert strings between different cases, such as camelCase to TitleCase.
* [sinon](https://www.npmjs.com/package/sinon), [mocha](https://www.npmjs.com/package/mocha), and [chai](https://www.npmjs.com/package/chai) to test your plugin.

# Common Coding Patterns

The following sections describe common coding patterns that you'll likely use in your plugin, along with a code sample.  Where possible, we also provide a link to one of our plugins as an additional example. 

## Throw an Error

To throw an error from your command, first add the error message to your messages Markdown file. Use a H1 header for the error name. We suggest you follow the [Salesforce CLI style convention](Write-Useful-Messages) of prefacing error names with `error` and warnings with `warning`. For example:

```markdown
# error.InvalidUsername

Invalid Username: %s. 
```

Load the message into your command with the `Messages.load` method and throw it using `message.createError`.  This code example builds on the sample `hello world` command. 

```typescript
import { SfCommand, Flags } from '@salesforce/sf-plugins-core';
import { Messages } from '@salesforce/core';

Messages.importMessagesDirectory(__dirname);
const messages = Messages.load('@salesforce/plugin-awesome', 'hello.world', [
  'summary',
  'description',
  'examples',
  'flags.username.summary',
  'error.InvalidUsername', // load the error from the messages file
]);

export type HelloWorldResult = {
  name: string;
  time: string;
};

export default class World extends SfCommand<HelloWorldResult> {
  public static readonly summary = messages.getMessage('summary');
  public static readonly description = messages.getMessage('description');
  public static readonly examples = messages.getMessages('examples');

  public static flags = {
    username: Flags.string({
      char: 'u',
      description: messages.getMessage('flags.username.summary'),
      default: 'World',
    }),
  };

  public async run(): Promise<HelloWorldResult> {
    const { flags } = await this.parse(World);
    // throw an error that's created using the error message defined in the messages file and provide the username to insert into the message.
    throw messages.createError('error.InvalidUsername', [flags.username]);
  }
}
```

When a user runs the command and runs into the error, it's automatically prefaced with `Error: `, such as:

`Error: Invalid Username: doesnt@work.org`

The [`Messages`](https://github.com/forcedotcom/sfdx-core/blob/main/src/messages.ts) class also contains the `createWarning` and `createInfo` methods for warnings and informational output. 

## Prompt the User

`SfCommand` contains a `prompt` method that encapsulates the [inquirer library](https://www.npmjs.com/package/inquirer). See the [inquirer's documentation](https://www.npmjs.com/package/inquirer#documentation) for different types of questions you can construct.

This code example show how to change the `run()` method in the sample `hello world` command to ask the user a question and change the output based on the answer. 

```typescript
import { SfCommand, Flags } from '@salesforce/sf-plugins-core';
import { Messages } from '@salesforce/core';

Messages.importMessagesDirectory(__dirname);
const messages = Messages.load('@salesforce/plugin-awesome', 'hello.world', [
  'summary',
  'description',
  'examples',
  'flags.name.summary',
]);

export type HelloWorldResult = {
  name: string;
};

export default class World extends SfCommand<HelloWorldResult> {
  public static readonly summary = messages.getMessage('summary');
  public static readonly description = messages.getMessage('description');
  public static readonly examples = messages.getMessages('examples');

  public static flags = {
    name: Flags.string({
      char: 'n',
      description: messages.getMessage('flags.name.summary'),
      default: 'World',
    }),
  };

  public async run(): Promise<HelloWorldResult> {
    const { flags } = await this.parse(World);
    const answers = await this.prompt<{ confirm: boolean }>({
      type: 'confirm',
      name: 'confirm',
      message: `Hello ${flags.name}! Is that your real name?`,
    });
    const message = answers.confirm ? `Hello ${flags.name}` : 'Hello ???';
    this.log(message);
    return { name: flags.name };
  }
}

```

## Spinners

`SfCommand` exposes a `spinner` class that you can use to put spinners on the terminal if your command takes a while to complete. These spinners are automatically suppressed if the `--json` flag is present.

This code example show how to change the `run()` method in the sample `hello world` command to sleep for a short time, but display the word `Loading...` and a spinner while it sleeps. 

```typescript
import { SfCommand, Flags } from '@salesforce/sf-plugins-core';
import { Messages } from '@salesforce/core';
import { sleep } from '@salesforce/kit';

Messages.importMessagesDirectory(__dirname);
const messages = Messages.load('@salesforce/plugin-awesome', 'hello.world', [
  'summary',
  'description',
  'examples',
  'flags.name.summary',
]);

export type HelloWorldResult = {
  name: string;
};

export default class World extends SfCommand<HelloWorldResult> {
  public static readonly summary = messages.getMessage('summary');
  public static readonly description = messages.getMessage('description');
  public static readonly examples = messages.getMessages('examples');

  public static flags = {
    name: Flags.string({
      char: 'n',
      description: messages.getMessage('flags.name.summary'),
      default: 'World',
    }),
  };

  public async run(): Promise<HelloWorldResult> {
    const { flags } = await this.parse(World);
    this.spinner.start('Loading...');
    await sleep(5000);
    this.spinner.stop();
    return { name: flags.name };
  }
}
```

## Progress Bars

`SfCommand` exposes a `progress` class that you can use to put progress bars on the terminal. These progress bars are automatically suppressed if the `--json` flag is present.

This code example show how to change the `run()` method in the sample `hello world` command to sleep for a short time, but display the words `Hello World Progress` and a progress bar while it sleeps.

```typescript
import { SfCommand, Flags } from '@salesforce/sf-plugins-core';
import { Messages } from '@salesforce/core';
import { sleep } from '@salesforce/kit';

Messages.importMessagesDirectory(__dirname);
const messages = Messages.load('@salesforce/plugin-awesome', 'hello.world', [
  'summary',
  'description',
  'examples',
  'flags.name.summary',
]);

export type HelloWorldResult = {
  name: string;
};

export default class World extends SfCommand<HelloWorldResult> {
  public static readonly summary = messages.getMessage('summary');
  public static readonly description = messages.getMessage('description');
  public static readonly examples = messages.getMessages('examples');

  public static flags = {
    name: Flags.string({
      char: 'n',
      description: messages.getMessage('flags.name.summary'),
      default: 'World',
    }),
  };

  public async run(): Promise<HelloWorldResult> {
    const { flags } = await this.parse(World);
    this.progress.start(0, {}, { title: 'Hello World Progress' });
    this.progress.setTotal(100);
    for (let i = 0; i < 100; i++) {
      await sleep(10);
      this.progress.update(i);
    }

    this.progress.finish();

    return { name: flags.name };
  }
}
```

## Use a Configuration File

You can easily create and use configuration files using the [ConfigFile class](https://forcedotcom.github.io/sfdx-core/classes/configfile.html) from `@salesforce/core`. The configuration file is located in the global `.sfdx` directory if `isGlobal` equals `true`. Otherwise it's located in your local project directory.

This code sample shows how to create a global configuration file called `myConfigFilename.json`, located in the global `.sfdx` directory. The example then shows how to set a key called `myKey` to the value `myvalue`. 

```typescript
import { ConfigFile } from '@salesforce/core';

class MyConfig extends ConfigFile {
  public static getFileName(): string {
    return 'myConfigFilename.json';
  }
}
const myConfig = await MyConfig.create({
  isGlobal: true
});

myConfig.set('mykey', 'myvalue');
await myConfig.write();
```

## Add a Configuration Variable

`sf` uses configuration variables to set CLI defaults, such as your default org (`target-org`) or the API version you want the CLI to use (`org-api-version`). You set and get configuration variables with the `sf config set|get` commands. You can define your own custom configuration variable that is also managed by the `sf config` commands. 

This example adds a Boolean configuration variable called `do-awesome-things`.  First create a file in your plugin called `configMeta.ts` with code similar to this:

```typescript
import { ConfigValue } from '@salesforce/core';

export enum ConfigVars {
  DO_AWESOME_THINGS = 'do-awesome-things',
}

export default [
  {
    key: ConfigVars.DO_AWESOME_THINGS,
    description: 'do awesome things',
    input: {
      validator: (value: ConfigValue): boolean => value != null && ['true', 'false'].includes(value.toString()),
      failedMessage: 'Must provide a boolean value.',
    },
  },
];
```

Then update the `package.json` file in the top-level directory of your plugin and add a `configMeta` property to the `oclif` section, like this:

```json
{
  "oclif": {
    "configMeta": "./lib/configMeta",
  }
}
```

You can then set the new configuration variable like this:

```
sf config set do-awesome-things=true
```

# Use Our Linter Rules to Improve Your Code

Linters help you write awesome code by flagging programming errors, bugs, stylistic errors and suspicious constructs. If you generate a plugin using our plugin generator (`sf dev generate plugin`), you'll also get our recommended linter rules to help you develop the best possible commands for your users. The rules are defined [here](https://github.com/salesforcecli/eslint-plugin-sf-plugin).

We recommend that you install the [eslint plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) in VS Code so that you get feedback in real time as you're developing.

Here's a list of our linter rules, and what they require or suggest you do:

* **sf-plugin/command-summary**: Requires that you put a static `summary` property on your command class. We require this property because the summary is used to produce the help content when the user provides the `-h` or `--help` flags.

* **sf-plugin/command-example**: Suggests that you put a static `examples` property on your command class. The examples become part of the long help content, outputted when using the `--help` flag. We highly recommend you provide a few examples, with brief descriptions, so your users understand different ways of using a command.

* **sf-plugin/no-duplicate-short-characters**: Prevents you from duplicating short characters in your flag definitions.

* **ssf-plugin/no-h-short-car**: Prevents you from using the `-h` short character for a flag because it's reserved for help.

* **ssf-plugin/flag-case**: Requires that you use `snake-case` flag names to be consistent with other commands in Salesforce CLI.

* **ssf-plugin/flag-summary**: Requires that you put a `summary` property on each flag definition so that users understand what the flag is intended for.

* **ssf-plugin/no-hardcoded-messages-flags**: Suggests that you use `messages.getMessage` to access the flag's summary, and optional description, from a Markdown file in the `messages` directory instead of hardcoding it.

* **ssf-plugin/no-hardcoded-messages-commands**: Suggests that you use `messages.getMessage` to access the command's summary, and optional description, from a Markdown file in the `messages` instead of hardcoding it.

* **ssf-plugin/json-flag**: Requires that you not use `json` for a flag name, because that flag is already provided by `SfCommand`.

# Command Properties

If you extend the base [`SfCommand` class](https://salesforcecli.github.io/sf-plugins-core/classes/sfcommand.html), you get lots of out-of-the-box functionality to develop highly usable commands.  Our command generator (`sf dev generate command`) creates a Typescript class for your new command that automatically extends `SfCommand`.

Here's a brief overview of the various class properties you can set to alter the behavior of your command. Check out [`SfCommand` class](https://salesforcecli.github.io/sf-plugins-core/classes/sfcommand.html) and the [oclif docs](oclif.io) to dig a little deeper. To see many of these properties in action, take a look at the [`DeployMetadata` class](https://github.com/salesforcecli/plugin-deploy-retrieve/blob/main/src/commands/deploy/metadata.ts#L25), which implements the `sf deploy metadata` core Salesforce CLI command. 

* `summary` - String that briefly describes the purpose of the command. Displayed with the `--help | -h` flags. 
* `description` - String that provides a more in-depth explanation of the command. Displayed with the `--help` flag. 
* `examples` - Array of strings that provide examples of how to use the command. Displayed with the `--help` flag. Pro tip: Rather than "hard code" the CLI command name in the corresponding messages Markdown file, such as `sf hello world`, use the string `<%= config.bin %> <%= command.id %>` instead. The CLI framework automatically inserts the command. 
* `aliases` - Array of strings that describe the different names that this command can be invoked by.
* `state` - Set to `beta` if you want your command to warn users that it's still in development.
* `hidden` - Set to `true` if you want to hide your command from users.
* `configurationVariablesSection` - [`HelpSection`](https://github.com/salesforcecli/sf-plugins-core/blob/main/src/util.ts#L17) that describes the configuration variables that can be used with this command. Only used for displaying help with the `--help` flag.
* `envVariablesSection`  - [`HelpSection`](https://github.com/salesforcecli/sf-plugins-core/blob/main/src/util.ts#L17) that describes the environment variables that can be used with this command. Only used for displaying help with the `--help` flag.
* `errorCodes`  - [`HelpSection`](https://github.com/salesforcecli/sf-plugins-core/blob/main/src/util.ts#L17) that describes the error codes that could be returned by the command. Only used for displaying help with the `--help` flag.
* `requiresProject` - Set to `true` if you want the command to throw an error if the user isn't running the command from inside a Salesforce project directory. 
* `enableJsonFlag` - Set to `false` to disable the `--json` flag for your command.

# Command Flags

Add flags to your commands to allow user input to modify the behavior of the command.  

## "Free" Flags

All commands automatically support the `--help` and `-h` flags for displaying long and short command help, respectively. If your command extends the base `SfCommand` class, it also supports the `--json` flag by default.

## Flag Types

Choose a flag type based on the behavior you want that flag to cause. Using a specific flag type helps you validate the format of the flag value that your user supplies.

This section lists the types you can choose for your new flag. Each section includes a code snippet that shows an example of declaring the flag in your command Typescript file; see the `summary` for a description of the type.  

See [`DeployMetadata` class](https://github.com/salesforcecli/plugin-deploy-retrieve/blob/main/src/commands/deploy/metadata.ts#L32) for the flags defined for the `sf deploy metadata` core Salesforce CLI command.

### `boolean`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-boolean-flag': Flags.boolean({
      summary: 'a flag that expects a true/false value', 
    }),
  }
}
```
The flag doesn't accept an actual value; simply specifying it at the command line sets it to `true`. Sample user input:

`--my-boolean-flag`

### `directory`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-dir-flag': Flags.directory({
      summary: 'a flag that expects a string that points to a directory', 
      exists: true, // optionally require the directory to exist
    }),
  }
}
```

Sample user input:

`--my-dir-flag /Users/romeo/sfdx-projects`

### `duration`

This flag takes the input value and converts it to a [Duration](https://forcedotcom.github.io/kit/classes/duration.html).

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-duration-flag': Flags.duration({
      summary: 'a flag that expects a string that can be converted to a Duration', 
      unit: 'minutes',
    }),
  }
}
```

Sample user input:

`--my-duration-flag 33`

### `enum`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

enum MyEnum {
  'A' = 'A',
  'B' = 'B',
  'C' = 'C',
}

class MyCommand extends SfCommand {
  public static flags = {
    'my-enum-flag': Flags.enum<MyEnum>({
      summary: 'a flag that expects a specific value defined by an enum',
      options: Object.values(MyEnum),
    }),
  }
}
```
Sample user input:

`--my-enum-flag B`

### `file`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-file-flag': Flags.file({
      summary: 'a flag that expects a string that points to a file', 
      exists: true, // optionally require the file to exist
    }),
  }
}
```
Sample user input:

`--my-file-flag /Users/romeo/sfdx-projects/list.json`

### `integer`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-integer-flag': Flags.integer({
      summary: 'a flag that expects a number', 
      min: 0, // optionally set the minimum acceptable number
      max: 100 // optionally set the maximum acceptable number
    }),
  }
}
```

Sample user input:

`--my-integer-flag 42`

### `string`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-string-flag': Flags.string({
      summary: 'a flag that expects a string value', 
    }),
  }
}
```
Sample user input:

`--my-string-flag "awesome string value"`

### `orgApiVersion`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-apiversion-flag': Flags.orgApiVersion({
      summary: 'a flag that expects a valid Salesforce API version', 
    }),
  }
}
```
Sample user input:

`--my-apiversion-flag 56.0`

### `requiredHub`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-devhub-flag': Flags.requiredOrg({
      summary: 'a flag that expects a username of a devhub org that you have authorized', 
    }),
  }
}
```

Sample user input:

`--my-devhub-flag devhub@example.com`

### `requiredOrg`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-username-flag': Flags.requiredOrg({
      summary: 'a flag that expects a username of an org that you have authorized', 
    }),
  }
}
```
Sample user input:

`--my-username-flag test-wvkpnfm5z113@example.com`

### `optionalOrg`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-optional-username-flag': Flags.requiredOrg({
      summary: 'a flag that expects a username of an org that you may or may not have authorized', 
    }),
  }
}
```

Sample user input:

`--my-optional-username-flag test-wvkpnfm5z113@example.com`

### `salesforceId`

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-sfid-flag': Flags.salesforceId({
      summary: 'a flag that expects a Salesforce ID', 
      length: 18, // optionally set the length of the id
      startsWith: '00D', // optionally set the string that the id must start with
    }),
  }
}
```

Sample user input:

`--my-sfid-flag 04t001122334455ABC`

### `url`

This flag takes the input value and converts it to a [URL](https://nodejs.org/api/url.html)

```typescript
import { Flags, SfCommand } from '@salesforce/sf-plugins-core';

class MyCommand extends SfCommand {
  public static flags = {
    'my-url-flag': Flags.url({
      summary: 'a flag that expects a url that can be parsed by node's URL class', 
    }),
  }
}
```
Sample user input:

`--my-url-flag https://developer.salesforce.com/docs`

## Flag Properties

Here's a list of of the most common flag properties you can use when defining a new flag. See [@salesforce/sf-plugins-core](https://salesforcecli.github.io/sf-plugins-core/) and the [oclif docs](https://oclif.io/docs/flags) for the full list.


- `summary` - Brief overview of the flag's purpose. Displayed with the `--help | -h` flags. 
- `description` - More in-depth explanation of the flag. Displayed only with the `--help` flag. 
- `char` - Short character that the user can use instead of the full flag name, such as `-p` instead of `--package-name`.
- `multiple` - set to `true` if the user can provide the flag multiple times in the same command execution, e.g. `sf do awesome things -i 1 -i 2 -i 3`
- `required` - set to `true` if the user is required to provide this flag on every command execution.
- `default` - provide the default value for a flag if it is not provided by the user.
- `hidden` - set to `true` if you want to hide the flag from the user.



# Write Your Functional Code

_Be careful writing this section!  The CLI team’s “coding best practices” might evolve as more 2pp/3pp create plugins.  We should include only those practices that won’t change.  If there isn’t then much to say, consider not including this topic at all._

* How to structure and organize your code base.
* All in one file, or in multiple files?
* Point to good examples in our own plugins.

# Work with Salesforce Orgs

* Describe and point to our libraries that work with Salesforce-specific features, such as:
    * SDR for deploy/retrieve
    * Packaging
    * STL (?)
    * More??
* Then point to examples of our own plugins that use these libraries. 

# Logging

You can add logging to your plugin using the [`Logger`](https://forcedotcom.github.io/sfdx-core/classes/logger.html) class from `@salesforce/core`.

## Add logging to a command

Let's add logging to the `hello world` command from the generated plug-in:

1. Open `src/commands/hello/world.ts` and update the import from `@salesforce/core` to include the `Logger` class:
```typescript
import { Messages, Logger } from '@salesforce/core';
```

2. Now create  child logger instance. The `Logger` class creates a root logger with some defaults, then other code like a command or library should create a child logger using the `Logger.child()` method. Replace the `run` method with this code: 


```typescript
public async run(): Promise<HelloWorldResult> {
  const log = await Logger.child(this.ctor.name);

  const { flags } = await this.parse(World);
  const time = new Date().toDateString();
  const message = `Hello ${flags.name} at ${time}`;

  log.debug(`Time: ${time} | Name: ${flags.name}`);

  this.log(message);
  return {
    name: flags.name,
    time,
  };
}
```

The first argument passed to `Logger.child` is the name of the child logger. In the example above we set it to `this.ctor.name` which is the name of the command class, but it can be anything you want, we will see how it is used in the next steps.

3. Let's make the logger print records to the terminal. For this you need to set the `DEBUG` environment variable, set it to `*` to see all log records or to `sf:LoggerName` to filter records by logger.
This time we want to see only logs from the `hello world` command so let's set `DEBUG` to `sf:World`:

bash/zsh:
```bash
export DEBUG='sf:World'
```

PowerShell:
```powershell
$Env:DEBUG = 'sf:World'
```

4. Run the hello world command using `bin/dev`, you should see log and command output:

```
./bin/dev hello world --name Astro
sf:World DEBUG Time: Wed Sep 7 2022 | Name: Astro +0ms
Hello Astro at Wed Sep 7 2022
```

5. After you are done make sure to unset the `DEBUG` environment variable:

bash/zsh:
```bash
unset DEBUG
```

PowerShell:
```powershell
$Env:DEBUG = ''
```

## Logging levels
The `Logger` class wraps [`Bunyan`](https://github.com/trentm/node-bunyan), which already set log levels, see [node-bunyan#levels](https://github.com/trentm/node-bunyan#levels) for more info.
If you need to specify a log level in your code use the [`LoggerLevel`](https://forcedotcom.github.io/sfdx-core/enums/LoggerLevel.html) enum from `@salesforce/core`:

```typescript
import { Messages, Logger, LoggerLevel } from '@salesforce/core';
...
const log = await Logger.child('test', {
  level: LoggerLevel.DEBUG // sets log level to 20.
})
...
```

## Log storage
Logs are saved to a file in the global `.sf` folder unless the environment variable `SFDX_DISABLE_LOG_FILE` is set to `true` and are rotated every 24hs or the rotation period specified in the `SF_LOG_ROTATION_PERIOD` environment variable (see: [node-bunyan#stream-type-rotating-file](https://github.com/trentm/node-bunyan#stream-type-rotating-file) for more details about the rotation period format).

Log records are only saved to a log file if the log level method used is the **same level or higher** than the level set in the logger instance.
By default the root logger sets the level to `warn`, in the example below we call both `debug` and `warn` methods but only the `warn` record will be saved to log file:

```typescript
log.debug('test1'); // log level: 20, below 40 so don't save it.
log.warn('test2');  // log level: 40, same level as the logger instance so record goes to file.
log.error('test3'); // log level: 50, above `warn` so it's saved to a file too.
```

If you want to set another log level other than `warn` you can do that while creating a child logger by passing the `level` key in an object as a second argument to `Logger.child`:

```typescript
import { Messages, Logger, LoggerLevel } from '@salesforce/core';

...

const log = await Logger.child(this.ctor.name, {
  level: LoggerLevel.DEBUG // sets log level to 20.
})

log.debug('test1'); // log level: 20, same level as the logger instance so record goes to file.
log.warn('test2');  // log level: 40, above `debug` so it's saved to a file too.
log.error('test3'); // log level: 50, above `debug` so it's saved to a file too.
...
```

# Common Errors

* TS Stuff: https://salesforce.quip.com/w820ACfH0QUQ#KNeAAAXTNK5
* Anything else???
