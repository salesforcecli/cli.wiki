# Get Started With `sf`

NOTE: This feature is a Beta Service. Customers may opt to try such Beta Service in its sole discretion. Any use of the Beta Service is subject to the applicable Beta Services Terms provided at Agreements and Terms. 

## Quick Start

Want to dive right in and read the rest of the documentation later? Here you go:

1. Install sf.
1. Run Through the Dreamhouse Example.
1. Check the Issues tab for known issues with `sf`, and to enter one yourself if necessary. 

## What Is `sf`?

`sf` is a new Salesforce CLI executable that provides a single set of commands for all Salesforce development. The new executable, `sf`, is bundled with Salesforce CLI so you can keep using the `sfdx` commands you know and love. But you can also start using the new `sf` commands that are designed for cross-cloud app development and deployment. The two executables are fully aware of each other, so, for example, you can start using `sf` commands on orgs you've already created or authorized with `sfdx` commands. 

## How Is `sf` Different from `sfdx`?

`sf` is similar to `sfdx` in that it's a command-line interface that simplifies Salesforce development and build automation. But it also includes some key new features and design changes. 

### New and Improved Features and Design

* The `sf` command hierarchy reflects a typical developer's workflow rather than Salesforce brands, products, or features. 

    For example, the top-level topics include configuring the CLI (`sf config`), logging into environments (`sf login`), deploying and retrieving (`sf deploy` and `sf retrieve`), and managing environments (`sf env`). Later sf releases will add top-level topics for creating scaffolded artifacts, running code, testing, and managing data.  

    As `sf` grows and embraces other Salesforce clouds, it will include their commands in this workflow-focused hierarchy instead of each product having its own command hierarchy. Because `sf` creates consistency across all these commands, it's easier and more intuitive to use, even when developing on a new cloud. 

* `sf` provides interactive commands that actively prompt you for required information rather than passively accepting flag values. Now you don't have to remember all the flag names or which are required, which in turn reduces errors. For example, `sf deploy` prompts you for the deployment environment and artifacts, level of testing, and so on. 

    Each interactive command has an environment-specific command for use in automated scripts. For example, `sf deploy metadata` has flags to specify the org you're deploying to, the metadata location, and so on.

* Improved `--help` output:

    * The short flag descriptions are grouped into logical groups for easier reading, which is especially useful when a command has many flags. 
    * All examples have brief explanations.
    * The long flag descriptions are displayed at the end of the `--help` output. In `sfdx`, the long flag descriptions don’t display in the `--help` output at all, they’re documented only in the Salesforce CLI Command Reference.

* The command output has been improved for readability and standardized. 

### Look Out: Differences Between `sf` and `sfdx`

* The commands to deploy and retrieve org metadata (`sf deploy|retrieve metadata`) don't yet include source-tracking functionality. If you want to use source-tracking in scratch orgs or sandboxes, keep using the `sfdx force:source:push|pull` commands for now.

* `sf` uses spaces between topics, commands, and subcommands rather than colons. For example, the `sf` command to get a configuration variable is `sf config get`; in `sfdx` it's `sfdx config:get`.

* Where appropriate, we've renamed `sfdx` flags in `sf` to include dashes in its name for better readability. For example, `--apiversion` in `sfdx` is now `--api-version` in `sf`. 

* In `sf`, you have two ways to use flags that take multiple values:

    * Specify the flag multiple times, with each flag taking a different single value. For example:

    ```bash
    sf deploy metadata --metadata ApexClass \
                       --metadata CustomObject \
                       --metadata AnotherCustomObject
    ```
    * Specify the flag one time, but separate all the values with a space:

    ```bash
    sf deploy metadata --metadata ApexClass CustomObject AnotherCustomObject
    ```

    * In sfdx you specify the flag one time and separate the values with commas:

    ```bash
    sfdx force:source:deploy --metadata ApexClass,CustomObject,AnotherCustomObject
    ```

* While equivalent `sf` and `sfdx` commands, such as `sf config set` and `sfdx config:set`, are interoperable and aware of each other, they produce different JSON output. 

### New and Changed Terminology

A quick word about these sf terms:

* **Environments**: A general term for the _thing_ you use the CLI to interact with, such as the org to which you deploy metadata. For beta, we support only environments that are Salesforce orgs. Future releases will include environments to which you deploy Salesforce Functions. 

    Commands for managing environments are grouped under the `sf env` topic, such as `sf env list`, which lists all the environments you've created or logged into.

* **Logging in**: In `sf` you _log into_ an environment, which authorizes the CLI to run other commands that interact with that environment. In `sfdx` we use the term _authorize_. 

* **Flags**: In `sf` we consistently use the term _flag_ in the documentation, such as the `--json` flag of a command. In `sfdx` we use the terms _parameter_, _flag_, and _option_ in the documentation, sometimes interchangeably.

* **Configuration variables**: In `sf`, you use _configuration variables_ to configure aspects of the CLI. In `sfdx` we call them _configuration values_. 
