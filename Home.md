# Getting Started With sf

NOTE: This feature is a Beta Service. Customers may opt to try such Beta Service in its sole discretion. Any use of the Beta Service is subject to the applicable Beta Services Terms provided at Agreements and Terms. 

## Quick Start

Want to dive right in and read the other gobbledygook later?  Here you go:

1. Install sf.
2. Run Through the Dreamhouse Example.

## What Is sf?

sf is a new Salesforce CLI executable that provides a single set of commands for all cross-Salesforce development. The new executable, sf, is bundled with Salesforce CLI so you can keep using the sfdx commands you know and love. But you can also start using new commands that are designed for cross-cloud app development and deployment. The executables are interoperable, so you can add the new sf commands to your current CI scripts and projects without reworking them.

## How is sf Different From sfdx?

sf is similar to sfdx in that it’s a command-line interface that simplifies Salesforce development and build automation. But it also includes some key new features and design changes. 

### New and Improved Features and Design

* The sf command hierarchy reflects a typical developer’s workflow rather than Salesforce brands, products, or features. 

    For example, the top-level topics include configuring the CLI (sf config), logging into environments (sf login), deploying and retrieving (sf deploy and sf retrieve), and managing environments (sf env). Later sf releases will add topics for creating scaffolded artifacts, running code, testing, and managing data.  

    As sf grows and embraces other Salesforce clouds, their commands will fit into the existing “jobs to be done” hierarchy rather than each cloud defining its own command hierarchy. 
* sf provides interactive commands that actively prompt you for required information rather than passively accepting flag values. For * example, sf deploy prompts you for the deployment environment and artifacts, level of testing, and so on. 
* Each interactive command has an environment-specific command for use in automated scripts, or if you prefer using flags. For example, sf deploy metadata has flags to specify the org you’re deploying to, the metadata location, and so on.
* Improved --help output:
    * The short flag descriptions are grouped into logical groups for easier reading, which is especially useful when a command has many flags. 
    * All examples have brief explanations.
    * The long flag descriptions are displayed at the end of the --help output. In sfdx, the long flag descriptions don’t display in the --help output at all, they’re documented only in the Salesforce CLI Command Reference.

* The command output has been improved and standardized. 

### Look Out: Differences Between sf and sfdx

* The commands to deploy and retrieve org metadata (sf deploy|retrieve metadata) don’t yet include source-tracking functionality.  

* sf uses spaces between topics, commands, and subcommands rather than colons. For example, the sf command to get a configuration variable is sf config get; in sfdx it’s sfdx config:get.
