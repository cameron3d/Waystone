# Waystone

A portable Windows addon manager for World of Warcraft Forever.

**[Download Waystone for Windows x64](https://github.com/cameron3d/Waystone/releases/latest/download/Waystone.exe)** · [Releases and SHA-256 checksums](https://github.com/cameron3d/Waystone/releases)

Save the executable in a writable folder and launch it. The app is unsigned. Download it from this repository and verify the SHA-256 against the release if Windows asks about the publisher. No GitHub sign-in or separate .NET installation is needed.

## Getting started

1. Close WoW. Check the selected game folder in **Settings**. If the game isn't detected, select the folder containing `_forever_` or the `_forever_` folder itself.
2. Choose **Browse** to install addons. Open a listing for in-game commands and version details.
3. Use **Updates** to install newer releases. Waystone checks GitHub on launch and when you refresh. App updates require confirmation and restart Waystone.
4. Start WoW and enable your addons on the character screen.

| Addon | In game |
| --- | --- |
| BiS Buddies | `/bb` opens gear wishlists and guild needs. |
| Emberfall | `/ember` opens the solo and party arcade. |
| Forever Bag Locks | `/baglocks` toggles item locks. |

Waystone reads addon metadata locally. It only offers downloads and updates for packages in this catalog. Before replacing or removing an addon, it moves the previous folder to `Interface\.Waystone\Backups`. Use **Backups** to restore it. Saved variables under WTF are left alone.

This distribution repository contains the update manifests and packaged addons. The portable app is under Releases. Waystone is an independent project and is unaffiliated with Blizzard Entertainment or CurseForge.
