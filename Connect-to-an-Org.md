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

8. Test your new command with `bin/dev`; use your username instead of `<your-org-username>`. Hopefully you'll see output similar to this (the org IDs have been truncated for security):

    ```
    bin/dev connect org --username <your-org-username>
    Connecting to <your-org-username>...
    Connected to <your-org-username> (<your-org-id>) with API version 56.0
    Found the following Accounts:
      • Acme: 001B...
      • salesforce.com: 001B...
      • Global Media: 001B000000RSM1HIAX
      • TestAccount: 001B000001M07u1IAB
      • xyz: 001B000000vmGJzIAM
      • Test1: 001B000001AQtROIA1
    ```

Pretty cool, huh. 