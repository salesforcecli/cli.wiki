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

