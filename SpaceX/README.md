# Grok Build

https://grok.com/product/build

Grok Build is the new name for Cursor, so the Grok Build recipes replace the Cursor recipes in the `Anysphere` folder (the app is still signed with the same bundle ID and team ID).

## Grok Build (app)

The `GrokBuild` recipes use the same download API as the old Cursor recipes (`https://api2.cursor.sh/updates/api/download/`) to find the DMG. Set `ARCH` to `universal` (default), `arm64` or `x86_64`.

## Grok Build CLI

The Grok Build CLI is the successor to the legacy Cursor CLI and the legacy Grok CLI. It is not bundled in the app.

No pre-packaged releases are provided for the CLI, with the documented install method being to curl down a script and pipe it to bash.
https://x.ai/cli/unified/install.sh

This recipe uses the same feed as the install script to find the version and the download URL.
https://x.ai/cli/unified/latest

Then it builds a package to install the signed `agent-host` binary in /usr/local/bin/ instead of the user's home directory, with `grok` (and `agent`, if nothing else owns that name) symlinked to it in a postinstall script. Set `ARCH` to `arm64` (default) or `x86_64`.

The version is read from the binary's code signature identifier (`agent-host-<version>-macos-<arch>`) so the binary does not need to be run.

## Migrating from Cursor

The `GrokBuild` and `GrokCLI` recipes import into Munki as new items (`GrokBuild` and `GrokCLI`) in the `SpaceX` repo path, so existing `Cursor` and `CursorCLI` items are not updated or replaced. Swap the old items for the new ones in your manifests, as Grok Build uses the same bundle ID as Cursor and the two should not be installed side by side.

The `GrokCLI` package only creates `/usr/local/bin/agent` if nothing else owns it (the legacy Cursor CLI also uses that name), and both the `GrokCLI` and `CursorCLI` uninstall scripts only remove a link that points at their own binary.

## NOTE

The per-user steps of the install script (selecting the update channel in `~/.grok/config.toml` and adding `~/.local/bin` to the PATH) are not performed, so `grok update` will not update a package installed this way. Updates should be delivered by re-running the recipe.

The CLI installation method has not been tested extensively. Please raise an issue if you experience any problems.
