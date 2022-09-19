Carefully design your commands and flags so your users quickly understand how they work. Also take time to plan your naming strategy.  To reduce cognitive load for your users, we recommend that all plugins follow our core plugin style guidelines. That way, your users don't need to learn a new naming system each time they adopt a new plugin.

# Command Structure

The [core Salesforce-provided commands](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_unified.htm) have this structure:

```
prompt> sf [topics] command [flags]
```

For example:
```
prompt> sf login    // command without a topic
prompt> sf deploy metadata   // command within a topic
prompt> sf generate metadata sobject   // command with both a top-level topic and subtopic
prompt> sf deploy metadata --metadata CustomObject --metadata ApexClass --test-level RunLocalTests
prompt> sf deploy metadata -m CustomObject -m ApexClass -l RunLocalTests 
```
The last two examples above are equivalent and show how to use long and short flag names.

# Topic and Command Guidelines

Minimize the levels of subtopic nesting. The more nesting, the more difficult it is for the user.  A good rule of thumb is that a topic or subtopic should have between 5 - 8 child subtopics or commands (combined). 

## Topic and Command Naming

* Topic names are singular.
* Topic and command names are lowercase.
* Topic and command names generally don’t have hyphens. Use a hyphen only if it’s a natural part of the name and not using it adds confusion.
* The core Salesforce CLI commands typically use these standard command names where appropriate:
    * `create`, `update`, `insert`, `upsert`, `delete`: Standard CRUD verbs
    * `get`, `set`, `unset`: For variables (config, environment) 
    * `describe`: Describe an object, etc. 
    * `list`: Outputs single column of data or name/value pairs
    * `display`:  Outputs more extensive information, such as multiple tables, long text, etc.
    * `run`, `execute`:  You _run_ tests, but _execute_ code. 

# Flag Guidelines

We highly discourage flags that branch the behavior of the command based on a value. For simplicity and ease of use, every command should perform one distinct task. The command's flags can modify how that task executes, but the flags shouldn't change the command's fundamental nature.

When creating a flag that accepts multiple values, design the flag so that users specify it multiple times rather than once with a comma-separated list of the values. For example, `--metadata` accepts multiple values and users run the command this way:

`sf deploy metadata --metadata ApexClass:MyClass --metadata ApexClass:MyOtherClass`
  
And not this way:
  
`sf deploy metadata --metadata ApexClass:MyClass,ApexClass:MyOtherClass`

## Flag Naming

We recommend that all long flag names are lowercase and use kebab-case (as opposed to camelCase or PascalCase) so that your commands are consistent with the rest of the Salesforce CLI.

Consider these ideas when naming your flag:

* For flags that accept a value, choose a long name that briefly describes the value, such as `--job-id`
* For flags of type Boolean, which alter the behavior of a command but don’t accept a value, choose a long name that briefly describes the flag’s effect, such as `--use-most-recent`.

We recommend using short names (single character) for any required flags to reduce the amount of typing the user has to do. Generally speaking, the short name should be the first letter of the flag name or the most dominant consonant in the name, such as `-i` for `--id` and `-c` for `--ignore-conflicts`.

Use PascalCase for the permissible values of option flags. For example, these are the permissible values for the `—test-level` flag of `sf deploy metadata`:  `NoTestRun`, `RunSpecifiedTests`, `RunLocalTests`, `RunAllTestsInOrg`.

Reserved flag names and short names:

- `--help` and `-h`
- `--version` and `-v`
- `--json`

The core Salesforce CLI commands uses these flag naming patterns:

* ID values
  * Short name: `-i`
  * Long name: The type of ID, such as `--testrun-id`

* File paths
  * Short name: `-f`
  * Long name: The type of file, such as `--csv-file` or `--definition-file`

* Directory paths
  * Short name: `-d`
  * Long name: The type of directory, such as `--output-dir` or `--source-dir`

* Names
  * Short name: `-n`
  * Long name: The type of name, such as `--field-name`

# Guidelines for Implementing Interactivity

The base `SfCommand` class exposes a [`prompt` method](https://salesforcecli.github.io/sf-plugins-core/classes/sfcommand.html#prompt) that allows you to prompt users for information.

Interactive commands are a powerful way to develop a great experience for your users. But keep these general guidelines in mind when implementing prompts.

## Ask as Few Questions as Possible

We recommend that you ask as few questions as possible so as to not overwhelm your users. Asking users dozens of questions all at once can cause decision fatigue and lead to a poor experience. Instead, ask the most meaningful and necessary questions to gather the information you need.

## Scripting

Many Salesforce CLI users leverage the `--json` flag to write scripts for their continuous integration (CI) environments. These users often load the JSON response into a JSON parsing utility like `jq`. As a result, the JSON output in stdout must be parsable or else these users' scripts fail.

If you implement a prompt on a command that supports `--json`, the resulting JSON isn't parsable because the prompts are part of the stdout.

We recommend one of the following:

- Develop commands that are either interactive or scriptable (support `--json`), but not both. In other words, if you plan for a command to be interactive, then disable the `--json` flag by setting `enableJsonFlag = false` on the command class that extends `SfCommand`.
- If you require a command that is both interactive and scriptable, then add flags that supply the same information gathered by the interactive prompt. You must use `this.jsonEnabled` before starting the prompt so that you don't accidentally prompt the user when they provide the `--json` flag.

## Mask Secrets

If you're prompting the user for sensitive information, we strongly recommend that you use the `password` type when defining the question so that the sensitive information isn't exposed. See [inquirer](https://github.com/SBoudrias/Inquirer.js#question) for details.

# Argument Guidelines

The core Salesforce CLI commands generally avoid the usage of positional arguments and instead opt for flags, which are more specific and don't depend on the user providing them in the correct order.

You're free, however, to use arguments if they better suit your needs. Our only recommendation is that you avoid using too many arguments in a single command because it can become burdensome on the user to provide the arguments in the right order.

# General Naming Guidelines

In addition to the specific naming guidelines for commands and flags already described, core Salesforce CLI commands follow these general naming guidelines.  

* Be consistent.
  * Especially across commands in the same topic.
  * Use common Salesforce, software development, and CLI terms.

* Be descriptive.
  - Command and flag names should provide insight on their functionality or intent.
  - Names should be expressive and identifying without being wordy.
  - Avoid names that are unique, terse, slang, clever, or “cute”.
  - Abbreviate only when necessary, such as:
    - When a term is exceptionally long or the short name is more common than the long name. 
    - The abbreviation is a common, well-known Salesforce term, such as org.
  - Consider Salesforce newbies and non-native English speakers and use simple and direct naming.

* Respect the user's intuition.
* Names should be predictable and memorable.
* Tailor to your user and their role: Salesforce admin or developer, ISV, subscriber, or even general DevOps with no Salesforce experience.


