# GameVault Remote Library

A [Playnite](https://playnite.link) library plugin that imports your [GameVault](https://gamevau.lt) server library and installs games straight from the server, without the GameVault desktop client.

## Features
- Imports the library with covers and titles from the server (Playnite metadata fills the gaps)
- Login with username/password or SSO
- Installs portable, software and setup-type games (extracts .zip/.tar/.7z, runs the installer, binds the install folder)
- Always installs the newest version the server has for a game (setup, portable or software; Linux-only versions are skipped)
- Setup games: after the download, a checklist lists every installer in it (the game, `DLC` installers, extras). Install ticks only the game; the ticked ones run one after the other into the same folder; the DLC installers that were run are recorded per game
- The archive is downloaded to the install folder by default (not `%TEMP%`, which is usually on a small system drive); the settings have a download folder field to put it elsewhere
- Right-click an installed game, "Install DLC / extra installers from GameVault...": downloads the setup set again and shows the checklist with everything except the game ticked
- Version order is decided by the plugin (highest version number wins), because the server's list order is not reliable
- Background installs with notifications; Linux games are tagged as Linux

## Setup
1. Install the `.pext` from the releases page (or build it yourself, see below).
2. Playnite → Add-ons → Libraries → GameVault Remote Library: enter the server URL (include `http://` for a local address), sign in, pick an install folder.
3. Install [7-Zip](https://7-zip.org) if your server serves `.7z` archives.

## Build
`dotnet build -c Release`, then copy `GameVaultRemote.dll`, `extension.yaml` and `icon.png` from `bin/Release/net462` into a `.pext` (zip) or into `%APPDATA%\Playnite\Extensions\GameVaultRemote`.

## Notes
SSO must be done through the server's public URL (the identity provider redirects there); you can switch to a local address afterwards.
