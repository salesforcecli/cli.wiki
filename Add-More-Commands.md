Saying hello to the world is always fun, but I’m sure you're ready to do more.  Let's add two more commands to your plug-in. 

# Call an External Service

Let's create a new command `sf call external service` that makes an HTTP request to an [external service](http://numbersapi.com/random/trivia?json) that returns an interesting fact about a number. The command has no flags other than the ones you get for "free" (`--help`, `-h` and `--json`). Note that when you enter the service's URL in your browser, it displays JSON with the interesting fact and some metadata about it. Okay, let's get going!

1. In a terminal, change to the top-level directory of your plug-in and run this command to generate the initial files (AKA scaffolding):

    ```
    sf dev generate command --name call:external:service
    ```
    The command prompts if you want to overwrite the existing `package.json` file, enter `y` so the file is updated with information about the new command. 

    The `--name` flag specifies the full colon-separated name of the command you want to create.  For example, if you want to create the command `sf do awesome stuff`, set `--name` to `do:awesome:stuff`.  

    The command generates these files, similar to the [files associated with the `hello world` command](#tour-the-generated-files):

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
    ```
    Hopefully you’ll see an interesting fact like this:
 
    `54 is the number of countries in Africa.`

    Let’s try the freebie flags, the ones that are magically available even though you didn't explicitly add them. First get help for the command:

    ```
    bin/dev call external service --help
    ```

    The help message isn't very useful yet because you haven't updated the boilerplate content in `messages/call.external.service.md`. We'll show an example of updating the help in the next example. Now let's run the command again but get JSON output instead of the default human-readable:

    ```
    bin/dev call external service --json
    ```

Good job adding a new command!  Now let’s create something more Salesforce-y. 

# Connect to an Org

Let's next work on a more complex command that connects to a Salesforce org and displays a list of all Account names and IDs. The command has one new flag, `--username`, for specifying the username of an org you’ve previously logged into with the `sf login org` command. 

1. In a terminal, change to the top-level directory of your plug-in and run this command to generate the initial files; answer `Y` to overwrite the `package.json` file:

    ```
    sf dev generate command --name connect:org
    ```
    Here's the list of generated files:

    * `src/commands/connect/org.ts`
    * messages/connect.org.md`
    * test/command/connect/org.nut.ts`

2. Open `src/commands/connect/org.ts` in your IDE. Let's  tackle the new flag first. 

3. Replace the generated code that defines the flags with this code, which defines a new `--username` flag with short name `-u`.  

    ```
     public static flags = {
        username: Flags.string({
          summary: messages.getMessage('flags.username.summary'),
          char: 'u',
          required:true,
        }),
      };
    ```
    After you make the code change, your IDE will likely complain about `flags.username.summary` with an error similar to this:

 
    `Argument of type '"flags.username.summary"' is not assignable to parameter of type '"summary" | "description" | "examples" | "flags.name.description"'.ts(2345)`

    Don't worry!  The error tells you that the messages file associated with this command (`messages/connect.org.md`) doesn’t contain a message for `flags.username.summary`. We'll fix the problem in the next step.

3. Open `messages/connect.org.md` in your IDE and add a new message by adding a new H1 Markdown header to the file, like this:

    ```
    # flags.username.summary

    Login username of the Salesforce org you want to connect to.
    ```

4. Back in the `org.ts` file, update the  `Messages.load` call near the top of the file by replacing `flags.name.description` with `flags.username.summary`. It should look something like this (remember to change `<plugin-name>` to your actual plug-in name!):

    ```
    const messages = Messages.load('<plugin-name>', 'connect.org', [
      'summary',
      'description',
      'examples',
      'flags.username.summary',
    ]);
    ```
    Okay, the new flag is ready to go!  Next, let’s work on the actual logic of the command. 

4. Update your `import` statements so they import the [@salesforce/core](https://github.com/forcedotcom/sfdx-core/blob/v3/src/exported.ts) and [jsforce](https://github.com/jsforce/jsforce) exports that you’ll use in the `run` method:

    ```
    import { SfCommand, Flags } from '@salesforce/sf-plugins-core';
    import { Messages, AuthInfo, Connection } from '@salesforce/core';
    import { QueryResult } from 'jsforce';
    ```
5. Update the command’s return type (`ConnectOrgResult`) with this code:

    ```
    export type ConnectOrgResult = QueryResult<{ Name: string; Id: string }>;
    ```
6. Update the `run` method with this code:

    ```
     public async run(): Promise<ConnectOrgResult> {
        const { flags } = await this.parse(ConnectOrg);
        this.log(`Connecting to ${flags.username}...`);
        const authInfo = await AuthInfo.create({ username: flags.username });
        const connection = await Connection.create({ authInfo });
        this.log(`Connected to ${flags.username} (${authInfo.getFields().orgId}) with API version ${connection.version}`);
        const result = await connection.query<{ Name: string; Id: string }>('SELECT Id, Name FROM Account');
        if (result.records.length > 0) {
          this.log('Found the following Accounts:');
          for (const record of result.records) {
            this.log(`  • ${record.Name}: ${record.Id}`);
          }
        } else {
          this.log('No Accounts found.');
        }
        return result;
      }
    ```
    Your new command should now be ready to test! 

7. If you haven't already, log into your test org with the `sf login org` command.  Run `sf env list` to see the orgs you've already logged into and their associated usernames. We'll use the username to test your new command.

   Having to log into an org before you work with it is standard Salesforce CLI practice. Think about `sf deploy metadata`: it too takes a username (via the `--target-org` flag) of the org you want to deploy to, and it's assumed that you've previously logged into it. 

8. Test your new command with `bin/dev`; use your username instead of `<your-org-username>`:

    ```
    bin/dev connect org --username <your-org-username>
    ```

    Hopefully you'll see output similar to this (the record IDs have been truncated for security):

    ```
    Connecting to <your-org-username>...
    Connected to <your-org-username> (<your-org-id>) with API version 56.0
    Found the following Accounts:`
      • Acme: 001B...`
      • salesforce.com: 001B...`
      • Global Media: 001B...
      • TestAccount: 001B...
      • xyz: 001B...
      • Test1: 001B...
    ```

Pretty cool, huh. 