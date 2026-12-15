# Changelog

## 2.1.0

- **Steam Workshop update alerts.** A new Workshop column shows when each mod was last updated on the Workshop, and ⬆ marks mods with a newer version than your copy. Mods you copied in by hand are flagged too. This uses Steam's public data, so no account is needed, and it can be turned off in **Tools**.
- **Saves tab.** Lists your saves with date, size and game version. For games that record it (CK3, Imperator, EU4), it also shows which mods each save was played with and whether they're installed. **Use this save's mods** sets your load order to match.
- **Desktop shortcuts for playsets.** Click **Shortcut** next to a playset to put a shortcut on your desktop. It switches to that playset and starts the game without opening the manager.
- **Mod details panel** under the mod list: thumbnail, version, the game version it was made for, tags, Workshop dates and description, with **Open folder** and **Workshop page** buttons.
- **Folder-link fallback for games that ignore `userdir.txt`.** **Link its folder to mine** moves the game's data into your folder and leaves a link where the game looks, so it keeps saving to the same place but everything lands in your folder. Newer files win, older copies are kept, and the original folder is kept as "(before link)".
- The "is the game really using my folder?" check now also counts the console history and settings files, and looks inside the install folder.

## 2.0.1

- **Checks the game really uses your folders.** The "User data folder" setting tells the manager where to look; it can't move the game by itself. Now the manager checks which folder each game has actually been writing its logs to. If that isn't the folder you set, a banner says where the game's data really is, with **Make it use my folder** and **Use its folder instead**.
- **Confirms after launch.** About two minutes after you start a game from the manager, it checks the game wrote to your user data folder (and so to your saves location). If it didn't, it tells you, and where it found the game writing instead.
- **Fixed `userdir.txt` for CK3 and Imperator.** These games read it from their `game` folder, not beside the .exe, so "Move all user data" did nothing for them before. A copy left in the wrong place is flagged and moved.
- Copying data to a new folder never overwrites files that are already there.
- Settings shows whether the game has really used the folder in the box, and when it last did.

## 2.0.0

- **New games:** Europa Universalis V (edits the active playset in `playsets.json`) and Victoria 3 (`content_load.json`), including their DLC.
- **Auto-update:** the app checks GitHub releases on start, then downloads, verifies and installs updates itself.
- **File-conflict checker:** a column per mod ("wins 12 · loses 3") and a detail window listing every overlapping file and which mod wins it.
- **Load order tools:**
  - drag-and-drop reordering
  - right-click menu with Steam Workshop page, open folder and copy name or path
  - **Sort by dependencies**
- **Pre-launch check** for missing or misordered dependencies, outdated mods and missing files, with "Fix order & launch".
- **Load orders:** export and import as a file, copy as text, and **undo last save**.
- **Save-game backups:** zip the whole saves folder in one click.
- Dark mode, sortable columns, remembered window size and tab, and a tabbed Settings window.
- Mods that are enabled but no longer installed are shown as "Not installed" instead of being silently dropped.

## 1.1.0

- DLC tab: switch individual DLC on or off for every supported game.

## 1.0.0

- First version: CK3, EU4, HOI4, Stellaris and Imperator.
  - mod library folders and save-folder redirect
  - version and compatibility columns
  - playsets
  - direct launch
