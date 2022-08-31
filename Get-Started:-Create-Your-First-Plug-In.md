_THIS DOCUMENT IS IN PROGRESS AND DEFINITELY NOT READY FOR PRIMETIME_

Let’s get started right away!

First set up your computer for Salesforce CLI plug-in generation, and then generate an initial sample plug-in that’s ready for your custom code. Then create a few example commands, just to see how that works, and you’ll be well on your way!

# Set Up Your Development Environment

Before you generate a new Salesforce plug-in, set up these prerequisites.

1. Install or update Node.js.

    To build a Salesforce CLI plug-in, you need the[ latest long-term support (LTS) version of Node.js](https://nodejs.org/en/download/). If you’re new to Node.js development, we suggest that you use nvm (Node Version Manager) to install Node.js. See [this installation script](https://github.com/nvm-sh/nvm#install-script) to install or update nvm.

    To check your Node.js version, run:

    ```
    node --version
    ```

    If your node version is earlier than 8 (or if you don’t have Node.js installed), run this command to install LTS:

    ```
    nvm install –-lts
    ```

    Then run this command to ensure nvm always loads the installed LTS version in new terminals:

    ```
    nvm alias "default" "lts/*"
    ```

2. Install the Yarn package manager.

    ```
    npm install -g yarn
    ```

3. Install [TypeScript](https://www.typescriptlang.org/) (target es2017.)

    ```
    npm install -g typescript
    ```

    Salesforce CLI plug-ins can use JavaScript instead of TypeScript, but the classes in the Salesforce DX core library are written in TypeScript.

4. Install or update Salesforce CLI.

    If you don’t have Salesforce CLI installed on your computer, see [Install the Salesforce CLI in the Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm#sfdx_setup_install_cli) to install both the `sfdx` and `sf` executables. After installing, update Salesforce CLI to ensure you’re on the latest version; this command updates both executables.

    ```
    sfdx update
    ```

5. We recommend you use [Visual Studio Code with Salesforce Extensions](https://developer.salesforce.com/tools/vscode) as your IDE, because it includes tools for developing on the Salesforce platform.

# Generate Your First Plugin and Run the Hello World Command

Use the interactive Salesforce Plug-In Generator, which is itself a plug-in, to create your own Salesforce CLI  plug-in.

1. Install the plugin-dev Salesforce CLI plug-in:

    ```
    sf plugins install @salesforce/plugin-dev
    ```

2. Change to the top-level directory where you want to generate your plug-in. For example:

    ```
    cd /Users/astro/salesforce-plugins
    ```

3. Run the interactive command:

    ```
    sf dev generate plugin
    ```

    You're prompted for information to populate your new plug-in, such as its name, description, author, and percentage of code coverage you want. The command clones the [plugin-template-sf GitHub repository](https://github.com/salesforcecli/plugin-template-sf) and installs the plug-in's npm package dependencies using `yarn install`.

    When the generate command completes, the new plug-in contains an example `sf hello world` command.  See [this section](#tour-the-generated-files) for a description of some of the generated files.

4. Change to the new plug-in directory, which is the same as the name you provided.

    ```
    cd my-plugin
    ```

5. To run the commands in your in-development plug-in from the top-level directory that your code lives in, precede the commands with `bin/dev`. For example, to run the sample `hello world` command:

    ```
    bin/dev hello world
    bin/dev hello world --name Astro
    ```

    To view the `--help` output for the command:

    ```
    bin/dev hello world --help
    ```

    As you create new commands, test them the same way. For example:

    ```
    bin/dev create webcart
    ```

5. When you’re ready to test-drive your plug-in, link your in-development plug-in to Salesforce CLI. From the top-level plug-in directory, such as `my-plugin`, run this command (be sure to include the period at the end!):

    ```
    sf plugins link .
    ```

   The command installs your plug-in in Salesforce CLI by creating a symlink to your `my-plugin` directory. After you link your plug-in, you can run your commands without using `bin/dev`. For example:

    ```
    sf hello world
    sf hello world -h
    ```

    The `-h` flag, which displays a shorter version of help messages, is available only when you link or install the plug-in.  It's not available when using bin/dev.

    To unlink the plugin, run:

    ```
    sf plugins unlink .
    ```

    To see which plug-ins you've installed or linked, run:

    ```
    sf plugins --core
    ``` 

# Tour the Generated Files

The `sf` plug-In Generator creates many files, some that support the entire plug-in, some for the `hello world` command. This table describes a handful of the important ones which you can use as templates when you start coding your own commands.

|**File**|**Description**|
|----------|-----------|
|`package.json`|Npm file that describes package dependencies and versions. |
|`src/commands/hello/world.ts`|Main TypeScript file that contains the code for the hello world command. The command imports and extends classes from [@salesforce/sf-plugins-core](https://github.com/salesforcecli/sf-plugins-core). When you add your own commands, you use the  [SfCommand abstract class](https://github.com/salesforcecli/sf-plugins-core#sfcommand-abstract-class).|
|`messages/hello.world.md`|Markdown file that contains the messages that make up the command help and errors. |
|`test/commands/hello/world.test.ts`|Unit tests. |
|`test/commands/hello/world.nut.ts`|Complex integration, smoke, and end-to-end tests. Also known as NUTS (non-unit-tests.)|

# Add More Commands

Saying hello to the world is always fun, but I’m sure you're ready to do more.  Let's add two more commands to your plug-in. 

## Call an External Service

Let's create a new command `sf call external service` that makes an HTTP request to an [external service](http://numbersapi.com/random/trivia?json) that returns an interesting fact about a number. The command has no flags other than the ones you get for "free" (`--help`, `-h` and `--json`). Note that when you enter the service's URL in your browser, it displays JSON with the interesting fact and some metadata about it. Okay, let's get going!

1. In a terminal, change to the top-level directory of your plug-in and run this command to generate the initial files (AKA scaffolding):

    ```
    sf dev generate command --name call:external:service
    ```
    The command prompts if you want to overwrite the existing `package.json` file, enter `y` so the file is updated with information about the new command. 

    The `--name` flag specifies the full colon-separated name of the command you want to create.  For example, if you want to create the command `sf do awesome stuff`, set `--name` to `do:awesome:stuff`.  

    The command generates these files, similar to the [files associated with the `hello world` command]((http://numbersapi.com/random/trivia?json)):

    * `src/commands/call/external/service.ts`
    * `messages/call.external.service.md`
    * `test/command/call/external/service.nut.ts`

    The Typescript files contain `import` statements for the minimum required Salesforce libraries, and scaffold some basic code. The new type names come from the value you passed to the `--name` flag.   

2. Install [Got](https://www.npmjs.com/package/got), our recommended npm HTTP library, by running this command:

    ```
    yarn add got@11.8.5
    ```

    Because the new command makes HTTP requests, you need an HTTP library. While you can use any library you want, we recommend Got because it’s simple yet full featured.  

3. Open up `src/commands/call/external/service.ts` in your IDE. 

4. Add this `import` statement to the top of the file, just below the copyright header:

    ```
    import got from 'got';
    ```

5. Let’s now handle the JSON returned by our new command when a user runs it with the `--json` flag, which all CLI commands have by default.   We want our command to return the JSON provided by the external service’s API.  The underlying CLI framework uses the return type of the command class’ `run` method, which in this case is `CallExternalServiceResult`. So replace the code for `CallExternalServiceResult` to reflect the service’s JSON: 

    ```
    export type CallExternalServiceResult = {
      text: string;
      number: number;
      found: boolean;
      type: string;
    };
    ```

6. Let’s next work with the command flags. Remember that our command doesn't have any flags beyond the default ones, so remove this code inside the `CallExternalService` class which declares a flag that we no longer need:

    ```
    public static flags = {
        name: Flags.string({
          description: messages.getMessage('flags.name.description'),
          char: 'n',
          required: false,
        }),
      };
    ```

    Then remove the `Flags` import from `@salesforce/sf-plugins-core` at the top of the file; the `import` statement should look like this:

    ```
    import { SfCommand } from '@salesforce/sf-plugins-core';
    ```
    
    Finally, remove `flags.name.summary` from the `Messages.load` method; it should look like this:

    ```
    const messages = Messages.load('juliet', 'call.external.service', [
      'summary',
      'description',
      'examples',
    ]);
    ```

7. The final coding step is to update the `run` method inside the `CallExternalService` class. This method is where you put all of your logic for your command. In our case, we want our command to make an HTTP GET request to the service API and return the result. Replace the  `run` method with this code:

    ```
     public async run(): Promise<CallExternalServiceResult> {
        const result = await got<CallExternalServiceResult>(
          'http://numbersapi.com/random/trivia?json'
        ).json<CallExternalServiceResult>();

        this.log(result.text);

        return result;
      }
    ```

    In the preceding code, note that `this.log` logs the interesting fact to the terminal only if the `–json` flag is _not_ provided. In other words, the underlying CLI framework is smart enough to know whether to log non-JSON output, like strings, to the terminal.

8. We're ready to test! Run the command from the command line using `bin/dev`.  Hopefully you’ll see an interesting fact, like shown below. 

    ```
    bin/dev call external service

    4200 is the number of standard size of a legion in the Roman Republic.
    ```

    Let’s try the freebie flags, the ones that are magically available even though you didn't explicitly add them. First get help for the command:

    ```
    bin/dev call external service --help
    ```

    The help message isn't very useful yet because you haven't updated the boilerplate content in `messages/call.external.service.md`. We'll show an example of updating the help in the next example. Now let's run the command again but get JSON output instead of the default human-readable:

    ```
    bin/dev call external service --json
    ```

Good job adding a new command!  Now let’s create something more Salesforce-y. 

## Connect to a Salesforce Org

# Next Steps
