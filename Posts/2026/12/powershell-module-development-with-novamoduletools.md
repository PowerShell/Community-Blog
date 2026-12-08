---
post_title: 'From a new project to a working PowerShell module in five commands'
user_login: 'stiwi-courage'
post_slug: powershell-module-development-with-novamoduletools
tags: PowerShell, Modules, Pester, Toolmaking, Automation
summary: 'Scaffold a module and combine build, tests, installation, and reload with Nova.'
---

Writing a PowerShell function is often the straightforward part. Turning several functions into a
module adds recurring work: arranging files, generating a manifest, running tests, copying
resources, and making sure the session is using the code you just changed.

I maintain **NovaModuleTools**, a free, open source module developed to bring those tasks together.
This walkthrough starts with a working example and uses local publish to handle the development
workflow in one command.

## Install once

Open PowerShell 7.4 or newer in an existing folder where you want to create a project, then install
Nova from PowerShell Gallery:

```powershell
Install-Module NovaModuleTools -Scope CurrentUser
```

Installation resolves Nova's required dependencies, including a compatible version of **Pester**.
With PowerShell's normal module auto-loading enabled, the next Nova command loads the module for
you. There is no separate Pester installation or import step.

## Create a working module

Start with the packaged example in your current folder:

```powershell
Initialize-NovaModule -Example -Path .
```

At the prompts, name the module `CommunityGreeting`, add a description and your author name, and
accept the suggested version and PowerShell version. Choose **No** for Git initialization and the
optional Agentic Copilot setup for this walkthrough.

Nova creates the project structure, configuration, command help, a public greeting function,
a private helper, a resource file, and tests. You have a working project to explore immediately.

Move into the generated folder, publish it locally, and call its example command:

```powershell
Set-Location ./CommunityGreeting
Publish-NovaModule -Local
Get-ExampleGreeting
```

The greeting is:

```powershell-console
Hello, Nova user!
```

That is five command lines from installation to a working module, plus the scaffold's interactive
questions. The module is now installed locally and loaded into the current session.

## Let local publish handle the workflow

The important command is `Publish-NovaModule -Local`. It:

- Builds the module and its manifest from the project sources.
- Runs the project's unit tests and build-validation integration tests.
- Copies the built module into the local module directory.
- Reloads the published copy into the current PowerShell session.

After editing your source or tests, run the same command again:

```powershell
Publish-NovaModule -Local
```

You can immediately use the updated commands. Nova handles the build, tests, copy, and reload;
you do not need to assemble a manual remove/build/test/import sequence.

Republishing the same numeric version replaces that version's installed directory. Other installed
versions remain available. Local publish does not send anything to PowerShell Gallery.

## Keep project decisions in one file

The generated `project.json` holds the project's metadata and workflow settings. You can start
with the scaffold's configuration and change settings as your module grows.

The example enables Pester coverage and includes both unit and built-module integration tests.
That means local publish checks the functions and validates that the assembled module can be
imported and used. Test results and coverage reports go under `artifacts/`.

Nova also adds the JSON schema reference used by Visual Studio Code for completion and validation.
You can edit settings with guidance from the editor rather than building a configuration file
from memory.

Write your functions in `src/public/`, keep helpers in `src/private/`, and maintain their tests
under `tests/`. Nova generates the distributable module in `dist/` and copies resources as part
of the build. Your everyday loop stays small: edit, publish locally, use the result.

For a project without the example content, omit `-Example` when you scaffold it. The optional
Agentic Copilot setup can also add Nova-maintained instructions and guidance files for assisted
development.

## Use the same project when it is time to share

The project configuration also supports the next delivery steps:

| Outcome | Nova command |
| --- | --- |
| Create NuGet or ZIP artifacts after building and testing. | `New-NovaModulePackage` |
| Build, test, and publish to a registered PowerShell repository. | `Publish-NovaModule` |
| Coordinate build, tests, Git-driven versioning, rebuild, and publication. | `Invoke-NovaRelease` |

Repository publication needs a selected repository and its credentials. Git-driven releases also
need a repository with commits. When you reach that point, configure your own package metadata
and follow the [Packaging & Delivery guide][delivery]. The sample's package and upload settings
are examples to replace before distribution.

The same build and test workflow can then be called from automation. You can keep developing with
local publish while using the delivery command that fits your release process.

## Learn more

The [Getting Started guide][quickstart] covers the example in more detail, and the
[project.json reference][configuration] explains the available settings and defaults.

- [NovaModuleTools documentation][nova]
- [NovaModuleTools source code][source]
- [NovaModuleTools on PowerShell Gallery][gallery]

[nova]: https://www.novamoduletools.com/
[source]: https://github.com/stiwicourage/NovaModuleTools
[gallery]: https://www.powershellgallery.com/packages/NovaModuleTools
[quickstart]: https://www.novamoduletools.com/getting-started.html
[configuration]: https://www.novamoduletools.com/project-json-reference.html
[delivery]: https://www.novamoduletools.com/packaging-and-delivery.html
