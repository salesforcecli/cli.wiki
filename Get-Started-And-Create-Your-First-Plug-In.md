_THIS DOCUMENT IS IN PROGRESS AND DEFINITELY NOT READY FOR PRIMETIME_

Let’s get started right away!

First set up your computer for Salesforce CLI plug-in generation, and then generate an initial sample plug-in that’s ready for your custom code. Then create a few example commands, just to see how that works, and you’ll be well on your way!

# Set Up Your Dev Environment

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

# Generate a Plug-in and Run the Hello World Command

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

See this doc: [Add More Commands](https://github.com/salesforcecli/cli/wiki/Add-More-Commands)

# Next Steps

Congratulations!  You've successfully generated a Salesforce CLI plug-in and added a few commands.  Now it's time to customize it for your specific purpose.  Here are the next steps on this exciting journey:

_Add links when content is available and organized_

* [Read more about what Salesforce CLI](XX) is all about and its architecture. 
* If you want to just dive right in, first read how to [design the commands](XX) in your plug-in, and which flags you want.  Then follow [our naming guidelines](XX) so your commands and flags feel and work similarly to the core Salesforce CLI ones.
* [Code your business logic.](XX) This is the "real" development work to implement your new commands and flags.  You'll also want to:
    * [Write useful messages, such as --help and errors.](XX)
    * [Create a great user interface.](XX)
* [Write robust tests.](XX)
