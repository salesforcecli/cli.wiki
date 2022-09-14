# General Naming Guidelines

As you design and implement your plug-in, take some time to plan your naming strategy. 

The core Salesforce-provided commands have this structure.

```
prompt> sf [topics] command [flags]
```

For example:
```
prompt> sf login
prompt> sf deploy metadata
prompt> sf env create scratch --edition=developer --alias my-scratch-org
```

The core Salesforce CLI commands follow these general naming guidelines.  

## Be consistent.
Especially across commands in the same topic.
Use common Salesforce, software development, and CLI terms.

## Be descriptive.
- Command and flag names should provide insight on their functionality or intent.
- Names should be expressive and identifying without being wordy.
- Avoid names that are unique, terse, slang, clever, or “cute”.
- Abbreviate only when necessary, such as:
  - When a term is exceptionally long or the short name is more common than the long name. 
  - The abbreviation is a common, well-known Salesforce term, such as org.
  - See XREF for a list of accepted abbreviations. 
- Consider Salesforce newbies and non-native English speakers and use simple and direct naming.

## Respect the user's intuition.

Names should be predictable and memorable.
Tailor to your user and their role: Salesforce admin or developer, ISV, subscriber, or even general DevOps with no Salesforce experience.

# Guidelines for Implementing Interactivity

The base `SfCommand` class exposes a [`prompt` method](https://salesforcecli.github.io/sf-plugins-core/classes/sfcommand.html#prompt) that allows you to prompt users for information.

This is powerful way to develop a great experience for your users. There are, however, some general guidelines that we suggest you keep in mind when implementing prompts:

## Ask as few questions as possible

Generally speaking we recommend that you ask a few questions as possible so as to not overwhelm your users. Asking dozens of questions to the user at once can cause decision fatigue and lead to a poor experience. 

Instead, try to ask the most meaningful and most necessary questions you can.

## Scripting

Many Salesforce CLI users leverage the `--json` flag to write scripts for their continuous integration environments. Often, these users will load the JSON response into a JSON parsing utility like `jq`. Because of this, the JSON output in stdout must be parsable or else these users' scripts will fail.

If you implement a prompt on a command that supports `--json`, then the resulting JSON will not be parsable since the prompts will be part of the stdout.

We recommend one of the following:
- Develop commands that are either interactive or scriptable (i.e. support `--json`) - not both. In other words, if you plan for a command to be interactive, then we suggest disabling the `--json` flag by setting `enableJsonFlag = false` on the command class.
- If you must have a command that is both interactive and scriptable, then add flags that will supply the information that would normally be gathered by the interactive prompt. You will also need to use `this.jsonEnabled` before starting the prompt so that you don't accidentally prompt the user when they provide the `--json` flag.

## Mask secrets

If you're prompting the user for sensitive information, we strongly recommend that you use the `password` type when defining the question so that the sensitive information isn't exposed. See [inquirer](https://github.com/SBoudrias/Inquirer.js#question) for more.


