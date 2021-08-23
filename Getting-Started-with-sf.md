# Quick Start

Want to dive right in and read the other gobbledygook later?  Here you go:

1. Install sf.
2. Run Through the Dreamhouse Example.

# What Is sf?

sf is a new Salesforce CLI executable that provides a single set of commands for all cross-Salesforce development. The new executable, sf, is bundled with Salesforce CLI so you can keep using the sfdx commands you know and love. But you can also start using new commands that are designed for cross-cloud app development and deployment. The executables are interoperable, so you can add the new sf commands to your current CI scripts and projects without reworking them.

# How is sf Different From sfdx?

sf is similar to sfdx in that it’s a command-line interface that simplifies Salesforce development and build automation. But it also includes some key new features and design changes. 

## New and Improved Features and Design
* The sf command hierarchy reflects a typical developer’s workflow rather than Salesforce brands, products, or features. 

* sf provides interactive commands that actively prompt you for required information rather than passively accepting flag values. For example, sf deploy prompts you for the deployment environment and artifacts, level of testing, and so on. 


## Look Out: Differences Between sf and sfdx
* The commands to deploy and retrieve org metadata (sf deploy|retrieve metadata) don’t yet include source-tracking functionality.  

* sf uses spaces between topics, commands, and subcommands rather than colons. For example, the sf command to get a configuration variable is sf config get; in sfdx it’s sfdx config:get.
