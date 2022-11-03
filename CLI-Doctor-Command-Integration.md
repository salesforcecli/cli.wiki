_***** THIS TOPIC IS IN PROGRESS *****_

## Doctor Command
The Salesforce CLI has a doctor command (`sf doctor --help`) for customers to run when they are having issues with the CLI.  The command inspects the CLI installation and environment, runs diagnostic tests, provides suggestions, and writes all data to diagnostic files.  Plugins can choose to integrate with this command to assist their users troubleshoot problems with plugin specific diagnostic tests.

## How to Integrate
For a plugin to run diagnostic tests when the doctor command runs follow these steps.  For a real example reference the [diagnostic test in the source plugin](https://github.com/salesforcecli/plugin-source/blob/main/src/hooks/diagnostics.ts).  Reference the Doctor source code [here](https://github.com/salesforcecli/plugin-info/blob/main/src/doctor.ts). 

1. Define a hook in your plugin's package.json oclif section in the following pattern where "plugin-name" is the name property in your package.json file:

`"sf-doctor-<plugin-name>": "./path/to/compiled/hook/handler"`

  E.g.,
  ```json
  "oclif": {
    "hooks": {
      "sf-doctor-@salesforce/plugin-source": "./lib/hooks/diagnostics"
    }
  }
  ```
2. If your plugin is written in TypeScript you will want to add a dev dependency in package.json for `@salesforce/plugin-info` for the SfDoctor type.  You'll want to use the latest version of the info plugin.

  E.g.,
  ```json
  "devDependencies": {
    "@salesforce/plugin-info": "^2.2.1"
  }
  ```
3. In the hook handler, define and export a hook function that will run when the doctor command is executed.

  E.g.,
  ```TypeScript
  // For TypeScript plugins, import the SfDoctor interface from plugin-info
  import { SfDoctor } from '@salesforce/plugin-info';

  // For TypeScript plugins, define the shape of the hook function
  type HookFunction = (options: { doctor: SfDoctor }) => Promise<[void]>;

  // export the function
  export const hook: HookFunction = async (options) => {
    return Promise.all([test1(options.doctor)]);
  };
  ```
  
4. The hook function should return the result of `Promise.all([test1(), test2()]);` so that all diagnostic tests in the plugin are executed.
5. Diagnostic tests can add JSON data to the doctor diagnostics report that was used by the tests using `doctor.addPluginData()`
6. Each diagnostic test can add the test name and status to the doctor using the global singleton `Lifecycle` class.

E.g.,
```TypeScript
  Lifecycle.getInstance().emit('Doctor:diagnostic', { testName, status });
```
The name of the event must be, "Doctor:diagnostic" and the payload must have the shape, `{ testName: string, status: string }` where status is one of `'pass' | 'fail' | 'warn' | 'unknown'`

7. Suggestions based on test results can also be added to the doctor using `doctor.addSuggestion()`

## Why Write Plugin-specific Diagnostic Tests
The simple reason is to decrease the number of frustrated experiences your plugin customers have.  Frustrated customers tend to require more information from plugin authors to be more successful, or they may stop using the plugin commands altogether.  To proactively assist customers with your plugin you can use doctor diagnostic tests to inspect CLI and plugin configuration to suggest actions they could take to have a better experience.  This isn't a replacement for good command error handling, but rather a way to educate and clarify usage within a complex system.  It's even possible to write a diagnostic test that only executes when the doctor command is run with a certain command.  E.g., `sf doctor --command="force:source:deploy -m ApexClass --apiversion=55.0"`.  The test could provide suggestions specific to that command.
