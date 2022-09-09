Salesforce CLI is a bundle of two executables: `sf` and `sfdx`. We first launched `sfdx` to develop and test your apps more easily on Salesforce Platform. With `sf`, we're bringing together a cross-cloud set of commands that streamline how you build and deploy across all Salesforce.

This guide focuses on how to develop `sf` plugins.  See [this guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_plugins.meta/sfdx_cli_plugins/cli_plugins.htm) for info on `sfdx` plugins.

# What Is a Salesforce CLI Plugin?

A plugin adds commands or features to Salesforce CLI. For example, the [plugin-deploy-retrieve](https://github.com/salesforcecli/plugin-deploy-retrieve) plugin provides commands to deploy and retrieve metadata to and from an org.

Salesforce CLI plugins are npm (Node.js package manager) packages. Node.js is a JavaScript runtime environment that supports execution outside of a browser. If you prefer strongly typed languages, don’t worry: We recommend that you use TypeScript, which transpiles to JavaScript. Salesforce Plugin Generator’s sample plugin uses TypeScript.

We recommend using TypeScript instead of JavaScript because it's strongly typed and thus better suited to large projects. The stronger types give a better IDE experience and reduce common programming mistakes that are easy to make but hard to debug.

A user installs a plugin by running `sf plugins install PLUGINNAME`, where `PLUGINNAME`  is an npm package on [npmjs.com](npmjs.com). To see your installed plugins and their versions, run `sf plugins`. To see which versions of the core Salesforce-provided plugins are installed on your computer, run `sf plugins --core`.

# Why Create a Salesforce CLI Plugin?

The Salesforce CLI core plugins provide commands and functionality to meet common needs that customers and partners have. But your team probably has specific needs. That's why Salesforce CLI is extensible. Perhaps you have specific tools that you want to use for code analysis as part of your CI/CD automation process. You could build a plugin that runs your bespoke code-analysis tool. Creating a plugin provides the benefits of a consistent user experience and a common framework.

One Trailblazer plugin that’s included in the core Salesforce CLI but was developed outside the core CLI team is [plugin-functions](https://github.com/salesforcecli/plugin-functions) to support Salesforce Functions.  With Functions, you write code in industry-standard programming languages, and run your code within the Salesforce trust boundary. The plugin contains all the Salesforce Functions-related commands to generate, deploy, run, and configure a Salesforce Function.

Because so much Salesforce functionality is surfaced in APIs, the sky's the limit as to what you can build. With Salesforce Plugin Generator, the [@salesforce/sf-plugins-core](https://github.com/salesforcecli/sf-plugins-core) and [@salesforce/core](https://github.com/forcedotcom/sfdx-core/tree/v3) libraries, and more, you have the tools you need to get started with Salesforce CLI plugin development.

# Knowledge and Skills for Salesforce CLI Plugin Development

Building a Salesforce CLI plugin requires different knowledge and skills than most Salesforce development. Before you dive too deeply into plugin development, familiarize yourself with these areas.

* [TypeScript](https://www.typescriptlang.org/)
* [Node.js](https://nodejs.org/en/)
* [npm](https://www.npmjs.com/) (Node.js Package Manager)
* [Yarn](https://classic.yarnpkg.com/lang/en/)
* [Salesforce Platform APIs](https://trailhead.salesforce.com/en/content/learn/modules/api_basics)

# Open Source Repositories

All the code that makes up the core Salesforce CLI is open sourced in GitHub repositories, from the [top-level cli](https://github.com/salesforcecli/cli) package to the individual plugins, such as [plugin-deploy-retrieve](https://github.com/salesforcecli/plugin-deploy-retrieve) and [plugin-login](https://github.com/salesforcecli/plugin-login). We highly recommend that you study this code to learn the best practices of Salesforce CLI plugin development.

# Salesforce CLI Architecture

To be written.  Some bullet points:
* CLI is open source.
* CLI itself is an npm package
* CLI comes with a bunch of “core” plugins, review some of them (env, login, config)
* Core CLI has a command hierarchy that mimics a developer’s workflow. You can choose to add your commands into this hierarchy, or you can do your own thing.  Briefly describe this hierarchy ( env, login/logout, deploy/retrieve, generate, run…) then point to [CLI Ref.](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference_unified.htm)
* Uses oclif as the base CLI framework

# How “sf” and “sfdx” Plugin Development Differs

To be written.

Audience is existing “sfdx” plugin developers.

Differences:
 * Markdown files for messages
 * Style and UX requirements (list a few)
 * sfdx commands use the SfdxCommand base class whereas sf commands use the SfCommand base class. Both of these classes offer developers different sets of freebies (ask MikeD for a short list of these freebies)
 * sf-specific linting in sf plugins (e.g. don't camelCase flags, etc...)
 * bundled plugins are required to generate JSON schema for all their commands which we use to ensure we don't release breaking changes

Commonalities

* oclif
* Typescript or Javascript