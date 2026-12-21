# DevPrep for WoW Forever

[Download the latest release](https://github.com/devshir007/DevPrep-Releases/releases/latest) · [Windows Companion](https://github.com/devshir007/DevPrep-Releases/releases/latest/download/DevPrep-Companion.exe)

DevPrep shows raid readiness, consumables, enchant options, character records and raid history. Open it in WoW with `/dp`. **Auctionator is required.** Install a compatible version separately.

## Choose how to install

- **Windows x64** — Download the standalone Rust companion, keep it outside the AddOns folder and run it. Confirm the game folder containing `Interface\AddOns`, usually `_forever_`. Choose **1** to install or update DevPrep and sync once. Choose **2** to check for releases every 15 minutes and sync local files every minute while the window stays open. Close it to stop. Restart WoW after installing addon files.
- **Manual** — Extract the DevPrep ZIP into `_forever_\Interface\AddOns`. Check that `DevPrep\DevPrep.toc` exists. If you have local imports, preserve your existing RaidImports.lua and GuildImports.lua. Regular in-game recording works independently.

The companion has a console menu. It does not install a service, require a GitHub login for public downloads or update its own executable. Download a new executable here when needed. The executable is unsigned.

## Raid imports

Choose **3** to process local combat logs only. Once the companion finishes, use `/reload` in WoW. The initial import can take several minutes. The companion caches previously read files and completed BiS comparisons. Active encounters require a completed combat log entry.

The importer reads Forever v22 combat logs and rolls saved by DevPrep. It uses local NAG talent data when available to identify builds. Optional Forever Leveling BiS comparisons require the installed addon, a supported build and a gear snapshot. The companion runs those local ranking modules in a restricted Lua environment. Keep your WoW installation, local cache, backups and generated imports private.

## Guild sharing

Use **Raid history → Share / import** for direct in-game transfers. For asynchronous exchange, agree on a **trusted private shared folder**. A restricted cloud-sync folder or network drive works. Everyone must have access to the same files. No DevPrep server is required.

1. In Companion choose **5** and enter the existing shared folder path on each computer. Use a dedicated folder outside WoW. Run **2** or repeat **1** when you want to exchange data.
2. Use `/reload` in WoW. Under **Raid history → Share / import**, switch **Guild receive** on for each character that should accept visits.
3. Select a personal raid and click **Send to guild**. Use `/reload` or log out to save the outgoing queue. Companion writes the selected visit to the folder on its next sync.
4. After the file reaches the recipient and their companion syncs, they can log in or use `/reload` to see it in **Shared visits**. Shared history holds 20 visits. Duplicate visits are skipped.

**Everyone with folder access can read the shared data.** Only share with trusted people. The files include player names, gear, rolls, prices and raid activity. The export excludes group chat, character GUIDs and private trade records. The companion sends no raid data to GitHub. Removing a local visit does not delete copies held by others. To disconnect the folder, enter OFF under option 5 and reload.

## Other guild addons

Option **7** manages additional trusted GitHub release repositories. Each must publish a stable release such as `v1.2.3` with a `Folder-1.2.3.zip` asset containing only `Folder/` and a matching `Folder/Folder.toc` version. Companion checks the GitHub asset digest and backs up the old installation under `WTF/DevPrepBackups`. Use only one updater per addon. To restore a backup, close WoW and Companion, then replace the addon folder with its saved copy.

This repository hosts public downloads. Private development files and guild data stay outside this repository.
