# DevPrep for WoW Forever

[Download the latest release](https://github.com/devshir007/DevPrep-Releases/releases/latest) · [Windows Companion](https://github.com/devshir007/DevPrep-Releases/releases/latest/download/DevPrep-Companion.exe)

DevPrep shows raid readiness, consumables, enchant options, character records and raid history. Open it in WoW with `/dp`. **Auctionator is required.** Install a compatible version separately.

## Choose how to install

- **Windows x64** — Download the standalone Rust companion, keep it outside the AddOns folder and run it. Confirm the game folder containing `Interface\AddOns`, usually `_forever_`. Choose **Sync now** to install or update DevPrep and sync once. Enable **Auto-sync** to check for releases every 15 minutes and sync local files every minute while the window stays open. Close it to stop. Restart WoW after installing addon files.
- **Manual** — Extract the DevPrep ZIP into `_forever_\Interface\AddOns`. Check that `DevPrep\DevPrep.toc` exists. If you have local imports, preserve your existing RaidImports.lua and GuildImports.lua. Regular in-game recording works independently.

The Windows executable is self-signed. Windows may show an untrusted publisher warning. If you have the old terminal version, download the desktop executable once.

Companion 0.3 checks for desktop updates on launch. When a newer build appears, use the update and restart button in the header or Settings. You can also check manually in Settings. Keep the executable in a writable folder. Companion verifies the GitHub asset checksum and saves the previous executable beside it in a backup folder. Earlier versions need a one-time manual upgrade.

## Character preview

Open **/dp → Home** for a 3D view of your equipped character. Select **Larger view**, drag to rotate, scroll to zoom or right-click to reset.

## Explore your history

The dashboard reads completed encounters from local combat logs. Confirm the game folder in **Settings**. Use **Combat logs → Scan logs** to refresh the dashboard without importing into WoW. Check **Activity** for progress.

- **Overview** shows your latest raid. Switch between DPS and HPS, hover over the graph for five-second samples, or click a point to inspect the pull. Red dots mark deaths.
- **Raid explorer** filters rankings by raid, boss and pull. Select a player to inspect their performance.
- **Players** shows trends across raids, ability breakdowns and deaths. Choose **Compare player** to overlay a second player. Gaps indicate missing attendance. Each player's rate uses their own recorded combat time.

- **Dungeons** uses the same charts, boss filters, wipes and rankings for party encounters. The addon keeps dungeon history separate from raid history.
- **Consumes** shows estimated costs using the first saved Auctionator quote for each item in that visit. Select a player for the items and pricing dates. A plus sign marks a partial estimate. Mana gems and healthstones are excluded from spending.
- **Leveling** shows XP gained, XP per hour, tracked play time, quests, deaths and progress for each character. Recording begins when the updated addon loads.

Use `/reload` or log out to save in-game observations, then **Combat logs → Scan logs**. Saved encounter summaries can appear without a log. The five-second timeline needs a detailed log.

The detailed samples stay in the local cache. Missing combat logs limit the history available in these graphs. For command-line options, run `DevPrep-Companion.exe --help`.

## Raid imports

Choose **Combat logs → Import to WoW** to process local combat logs only. Once the companion finishes, use `/reload` in WoW. The initial import can take several minutes. The companion caches previously read files and completed BiS comparisons. Active encounters require a completed combat log entry.

The importer reads Forever v22 combat logs and rolls saved by DevPrep. It uses local NAG talent data when available to identify builds. Optional Forever Leveling BiS comparisons require the installed addon, a supported build and a gear snapshot. The companion runs those local ranking modules in a restricted Lua environment. Keep your WoW installation, local cache, backups and generated imports private.

## Dungeon records and item search

**Settings** controls raid and dungeon combat logging separately. For individual hit and heal records, use **Combat logs → Import to WoW** in Companion and type `/reload`.

**Search item** includes 23,972 English item names from the Forever client and EG Link by Efficient Games. **Unlocks** shows quest item icons, tooltips and progress.

**Dungeons** shows elapsed time from the first boss pull through the last encounter. Fastest badges compare two or more runs on one character with matching difficulty and the same two or more bosses, all defeated. Ties share the badge.

In WoW, use **/dp → Search item** to look up a name, ID or item link and browse uses. Naowh Forever Professions can supply extra crafting results. The **Enchants** tab shows turn-in materials for quest enchants.

In **Search item**, hover a drop row to see its source. Portraits, locations and estimated rates appear when available. Classic estimates come from older loot tables and may differ in Forever.

## Guild directory

In WoW, open **/dp → Guild** to find guildmates by profession and minimum skill. Select **Online only** to find someone available, then click a member to open a whisper. The directory uses WoW’s guild roster and works independently of Companion and the shared folder.

To share recipes, open **Guild → Share crafts** and open each primary profession once. Click a profession marked **>** to browse the online member’s learned recipes. This uses in-game addon messages between updated DevPrep users. Sharing is optional per guild and requires no Companion.

## Guild sharing

Use **Raid history → Share / import** for direct in-game transfers. For asynchronous exchange, agree on a **trusted private shared folder**. A restricted cloud-sync folder or network drive works. Everyone must have access to the same files. Google Drive, OneDrive and Dropbox can sync the folder. Give senders write access and keep the files available offline. Each person chooses their own local path. Drive letters may differ. No DevPrep server is required.

1. In Companion choose **Guild sharing → Choose folder** and select the existing shared folder path on each computer. Use a dedicated folder outside WoW. Enable **Auto-sync** or repeat **Sync folder** when you want to exchange data.
2. Use `/reload` in WoW. Under **Raid history → Share / import**, switch **Guild receive** on for each character that should accept visits.
3. Select a personal raid and click **Send to guild**. Use `/reload` or log out to save the outgoing queue. Companion writes the selected visit to the folder on its next sync.
4. After the file reaches the recipient and their companion syncs, they can log in or use `/reload` to see it in **Shared visits**. Shared history holds 20 visits. Duplicate visits are skipped.

**Everyone with folder access can read the shared data.** Only share with trusted people. The files include player names, gear, rolls, prices and raid activity. The export excludes group chat, character GUIDs and private trade records. The companion sends no raid data to GitHub. Removing a local visit does not delete copies held by others. To disconnect the folder, choose **Guild sharing → Disconnect** and reload.

## Other guild addons

**Addons → Add source** lets you manage additional trusted GitHub release repositories. Each must publish a stable release such as `v1.2.3` with a `Folder-1.2.3.zip` asset containing only `Folder/` and a matching `Folder/Folder.toc` version. Companion checks the GitHub asset digest and backs up the old installation under `WTF/DevPrepBackups`. Use only one updater per addon. To restore a backup, close WoW and Companion, then replace the addon folder with its saved copy.

This repository hosts public downloads. Private development files and guild data stay outside this repository.
