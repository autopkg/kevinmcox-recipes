# Cursor and Cursor CLI

## DEPRECATED

Cursor is now Grok Build, and the Cursor CLI is superseded by the Grok Build CLI. Use the recipes in the [SpaceX](../SpaceX) folder instead (`GrokBuild` and `GrokCLI`).

* Announcement: https://grok.com/news/cursor-is-now-grok-build
* Changelog (marks the Cursor CLI as legacy): https://grok.com/product/build/changelog

The `Cursor` recipes now output a deprecation warning and stop processing, as the app was renamed to `Grok Build.app` and they no longer work. The `CursorCLI` recipes output a deprecation warning but still work for now.

## Cursor CLI

https://cursor.com/cli

No pre-packaged releases are provided for Cursor CLI with the only install method being to curl down a script and pipe it to bash.

This recipe uses the install script to find the version and download URL.
https://cursor.com/install

Then it builds a package to install in /usr/bin/ instead of the user's home directory.

## NOTE

I do not currently use Cursor CLI so have not tested this installation method exstensively. Please let me know if you experience any issues.
