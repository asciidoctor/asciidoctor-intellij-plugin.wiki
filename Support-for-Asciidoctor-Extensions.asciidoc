WARNING: This is an experimental feature starting with version 0.23.0. While it is experimental, names, conventions and functionality may change. Development is tracked in ticket https://github.com/asciidoctor/asciidoctor-intellij-plugin/issues/220[#220]

## Problem

When you use extensions for Asciidoctor, you want to see their effect on the preview rendered within your JetBrains IDE. 

## Solution

The plugin will search the directory _.asciidoctor/lib_ in the root of the project and load all files with the extension "rb" as Asciidoctor extensions.

## Behavior

The user working with the IDE needs to trust the Ruby code of the extensions, as the Ruby code will run with the privileges of the user.
When a developer runs for example a build script in a repository, executing some else's code is expected behavior.
Running someone else's code when viewing an Asciidoctor document is unexpected. 
Therefore the user needs to confirm to enable Asciidoctor extensions once per project and IDE restart.

## Example

Please see the Arquillian Smart Testing project for an example: https://github.com/arquillian/smart-testing/tree/master/.asciidoctor/lib

## Ecosystem

While this is currently only supported by the IntelliJ plugin, you can use Asciidoc's command line to render your output with the plugins from the _.asciidoctor/lib_ directory.

