# Hyura Mod Manager (HMM)

HMM is a Windows mod manager for games built on **RE Engine**, **MT Framework** and
**Unreal Engine**, plus any game whose mods use HMM's own **Hyura** format.

It keeps every mod in its own folder, deploys only what you enable, and puts the
original game files back when you disable a mod. It understands Fluffy `modinfo.ini`
packages, REFramework plugins, Unreal `.pak` and LogicMods files, loose Lua/DLL mods,
plain overwrite mods, and Hyura packages.

![Hyura Mod Manager managing mods for Spore: Galactic Adventures](docs/mod-manager.png)

<p align="center">
  <a href="https://github.com/TaylorHyura/Hyura-Mod-Manager/releases">
    <img src="https://img.shields.io/badge/Releases-View%20on%20GitHub-2ea44f?style=for-the-badge" alt="View HMM releases">
  </a>
</p>

> **Status: pre-release.** HMM is under active development. The first stable release
> will be `1.0.0`; until then, keep your backups and expect changes. Pre-release builds
> are published on the Releases page.

## Download

Download the latest pre-release from the
[Releases](https://github.com/TaylorHyura/Hyura-Mod-Manager/releases) page. The archive
is portable and self-contained: no installer and no separate .NET install are needed.

1. Download the latest release archive.
2. Extract it to a writable folder, such as `C:\Games\HMM`. Do not run it from inside
   the archive or from `Program Files`.
3. Run `HyuraModManager.exe`.

HMM keeps its settings, mods and backups beside the executable, so moving the folder
moves your setup.

If Windows SmartScreen shows a warning for a new build, confirm the download came from
this repository's Releases page before running it.

## Features

- **Game library** - Browse the official and community catalogs and add the games you
  own. Covers are cached, so the library works offline.
- **Install in one step** - Select one or many `.zip`, `.rar`, `.7z` or `.pak` files and
  HMM extracts, sorts and deploys them. Each mod gets its own folder.
- **Automatic format detection** - HMM recognizes Fluffy, REFramework plugin, Unreal
  pak and LogicMods, Lua/DLL, overwrite and Hyura mods, and places the files where that
  game loads them.
- **Mod details** - Names, versions, authors, descriptions and covers come from the mod
  itself, the Nexus file name, or the Nexus API when a key is set.
- **Preview images** - Component screenshots open in a cover gallery, starting on the
  image you clicked.
- **Control down to one file** - Enable or disable a whole mod, one component, or a
  single file. Drag rows to decide which mod wins a conflict.
- **Backups and restore** - The first time a mod overwrites a game file, HMM moves the
  original aside and restores it when the mod is disabled or removed.
- **Dependencies** - Install per-game loaders such as REFramework or UE4SS from inside
  HMM.
- **Updates and reinstall** - Check installed mods against Nexus and update from a new
  archive without losing the mod's place, or reinstall from the original file.
- **Virtual deploy mode (experimental)** - Link mod files into the game at launch
  instead of copying them, so the game folder stays untouched. A small background helper
  keeps the links alive after HMM closes and exits with the game. While the game runs,
  its mods are read-only. The mode is per game, off by default, and not recommended yet.
- **Desktop shortcuts** - The arrow next to **Launch Game** creates a shortcut that
  starts the game through HMM, using the game's own icon. It works in both deploy modes.
- **Themes and accessibility** - Light, Dark, Graphite Dark and Auto themes, keyboard
  focus styles, and accessible control names.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/my-games.png" alt="My Games"><br><sub><b>My Games</b> &mdash; your game library</sub></td>
    <td width="50%"><img src="docs/browse.png" alt="Browse"><br><sub><b>Browse</b> &mdash; official and community catalogs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/dependencies.png" alt="Dependencies"><br><sub><b>Dependencies</b> &mdash; loaders such as REFramework or UE4SS</sub></td>
    <td width="50%"><img src="docs/settings.png" alt="Settings"><br><sub><b>Settings</b> &mdash; Nexus API key, theme and Nexus links</sub></td>
  </tr>
</table>

## Requirements

- Windows 10 or 11 (64-bit)
- A writable folder for the app and its data
- Optional: a Nexus Mods API key for metadata and update checks. Manual installation
  works without one.
- Virtual deploy mode needs an internet connection the first time it is used, to
  download the virtual filesystem components.
- If a release note lists the .NET 10 Desktop Runtime as a requirement, install the
  [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) before
  launching HMM.

## First run

1. Open **Settings**. Optionally paste a Nexus API key from
   <https://www.nexusmods.com/settings/api-keys>, and choose a theme.
2. On **Home**, switch to **Browse**, add the games you want, then switch back to
   **My Games**.
3. Open a game, choose **Game Settings**, and set the game's install directory.
4. If the game needs one, open **Dependencies** and install its loader, such as
   REFramework or UE4SS.
5. Choose **Install Mod** and select one or more mod archives.
6. Toggle mods on or off, drag rows to set priority, and double-click a mod to manage
   its components or individual files.

The game path is checked during deployment. If the folder does not contain the game
executable, HMM keeps the mod list but does not copy files into it.

## Supported games

HMM reads its game list from the
[HMM-Supported-Games](https://github.com/TaylorHyura/HMM-Supported-Games) catalog, so a
game can be added without a new HMM release. There are two tiers:

- **Officially Supported** - tested by the HMM maintainer.
- **Community Supported** - added by players and modders, reviewed before merging.

Both tiers work the same in the app; the split only shows where a game came from.

### Adding a game

If a game is missing from Browse, you can add it to the catalog:

1. Fork [HMM-Supported-Games](https://github.com/TaylorHyura/HMM-Supported-Games).
2. Add one entry to `lists/community_list.json`.
3. Test the entry in HMM: the game should appear in Browse, its cover should load, and
   a typical mod should install to the right folder.
4. Open a pull request. The
   [catalog contribution guide](https://github.com/TaylorHyura/HMM-Supported-Games/blob/main/CONTRIBUTING.md)
   lists the fields, path rules and checks.

An entry describes the game, not the mods:

| Detail | What it is for |
| --- | --- |
| `ID` and `Name` | Stable identifier and the name shown in HMM. |
| `Engine` | Which built-in support HMM uses (table below). |
| `Executable` | The game's main `.exe`, relative to the install folder. HMM uses it to confirm the game is installed. |
| `CoverURL` | A direct HTTPS link to a portrait cover. |
| `ModDirectories` | Unreal Engine only: where pak, LogicMods, Lua and hook files go. |
| `Dependencies` | Loaders the game needs, with a direct download link. |

HMM has built-in support for these engines:

| `Engine` value | What HMM installs |
| --- | --- |
| `REEngine` | REFramework plugin DLLs, Fluffy-style `modinfo.ini` packages (including addons), and loose files that override game PAKs. |
| `MTFramework` | `nativePC`-style archives and overwrite mods. |
| `UnrealEngine` | `.pak` mods, LogicMods, loose Lua and DLL mods (UE4SS-style), and overwrite/loader mods. Requires `ModDirectories`. |
| `RenderWare` | No native format; Hyura packages still install. |

Any engine works when the mod is a **Hyura package**, because HMM installs the package
itself instead of relying on engine detection. For a game without a native engine
entry, use the engine's name; only Hyura packages will install for it.

## Hyura mod format

Hyura is HMM's native, engine-independent mod format. A Hyura package is a `.zip`,
`.rar` or `.7z` with a `hyuramod.json` manifest, ideally at the archive root. HMM
installs the manifest's components instead of guessing an engine layout, so the same
package works on any engine as long as its component folders mirror the game's install
directory.

```json
{
  "Name": "Example Mod",
  "Description": "Short description shown in HMM.",
  "Version": "1.2.0",
  "Author": "YourName",
  "PreviewImage": "preview.png",
  "Components": [
    { "Name": "Main files", "Type": "Main", "Path": "main" },
    { "Name": "Optional addon", "Type": "Addon", "Path": "addon" }
  ]
}
```

```text
ExampleMod.zip
├─ hyuramod.json
├─ preview.png
├─ main\natives\...      - deployed as-is
└─ addon\natives\...
```

Top-level fields:

| Field | Required | Behaviour |
| --- | --- | --- |
| `Name` | Yes | Mod name shown in HMM and used for the installed folder. |
| `Description` | No | Shown in the details panel. |
| `Version` | No | Defaults to the install date (`dd.MM.yy`); included in the folder name. |
| `Author` | No | Defaults to `Unknown`. |
| `PreviewImage` | No | Path relative to the archive root; copied and resized into the mod's cover. |
| `Components` | Yes | Each entry becomes a component; a manifest with none installs no files. |

Component fields:

| Field | Required | Behaviour |
| --- | --- | --- |
| `Path` | Yes | Folder inside the archive, relative to its root. Entries with an empty path are skipped. |
| `Name` | Recommended | Component label; falls back to the mod name. |
| `Type` | No | `Main` by default. `Addon` (any casing) installs the component disabled. |
| `OrderingPath` | No | Subfolder whose files follow the mod's load order. See below. |
| `OrderingType` | No | How `OrderingPath` is applied. `File` (default) prefixes each file with `<priority>_<id>_`; `Folder` moves the files into the generated folder instead. |
| `Description` | No | Shown in the component manager's details panel. |
| `PreviewImage` | No | Removed from the deployed files; not shown yet. |

What HMM does with the files:

- Everything under `Path` is moved as-is, keeping its folder structure, so it must
  match the game's install directory.
- With `OrderingPath` set, files under it follow the mod's priority: `OrderingType:
  "Folder"` moves them into a generated `<priority>_<id>_<name>_<version>` folder,
  and `File` (the default) prefixes each file with `<priority>_<id>_`.
- Documentation is discarded: files matching `readme`, `read-me`, `read_me`, `credits`,
  `changelog`, `troubleshooting` or `.url`. `.txt` files are kept only when the name
  contains `config`.
- `hyuramod.json` and the declared preview image are not deployed.
- Components that end up with no files are dropped.

HMM searches the whole archive for `hyuramod.json` and uses the first one it finds, so
keep exactly one, at the archive root.

## Backups and safety

Before HMM overwrites a game file for the first time, it moves the original to
`BackupFiles\<game-id>`. Disabling or uninstalling the mod restores the backup once no
other enabled mod needs it.

Keep `BackupFiles` until you are happy with your setup. If something goes wrong, disable
the mod in HMM first; manually deleting backups can make the original game files
impossible to restore.

## Data folders

Everything is relative to the folder containing `HyuraModManager.exe`:

| Path | Contents |
| --- | --- |
| `AppSettings.json` | Theme, Nexus API key, added game IDs, and per-game install paths |
| `SupportedGames\` | Catalog entries for the games you added |
| `ModLists\` | Installed mods, components, priorities, and enabled state per game |
| `InstalledMods\` | Extracted mod files, one folder per mod |
| `DownloadedFiles\` | Original mod archives and dependency downloads |
| `BackupFiles\` | Original game files moved aside during deployment |
| `Cache\` | Deployment state, file records, and cached cover images |
| `usvfs\` | Virtual filesystem components, downloaded when virtual mode is first used |

> The Nexus API key is stored in `AppSettings.json` in plain text. Keep the HMM folder
> private, and do not share or commit `AppSettings.json`.

## Troubleshooting

- **A mod is installed but not visible in the game.** Check the game path in
  **Game Settings**, make sure the mod and its components are enabled, and confirm any
  required loader is installed under **Dependencies**.
- **A game is not in Browse.** Check the catalog first. If it is missing, request or
  add it in [HMM-Supported-Games](https://github.com/TaylorHyura/HMM-Supported-Games).
- **A mod does not appear correctly in HMM.** Check that the archive uses a supported
  format and that its folders match the game's install layout. A Hyura package with a
  `hyuramod.json` manifest is the most reliable option.
- **A game launched in virtual mode starts without mods.** Virtual deploy mode is
  experimental. Launch the game with **Launch Game** instead of Steam, and switch the game
  back to **Copy** in **Game Settings** if the mods still do not load.
- **HMM does not start.** Extract the whole release archive, install the .NET Desktop
  Runtime if the release requires it, and check whether antivirus software quarantined
  a file.
- **I want to undo everything.** Disable or uninstall the mods in HMM so the backups are
  restored. Keep `BackupFiles` until the game is back to normal.

## Reporting issues

Use the [Issues](https://github.com/TaylorHyura/Hyura-Mod-Manager/issues) page for HMM
bugs and feature requests.

Please include:

- the HMM version shown in the sidebar,
- your Windows version,
- the game and mod you were using,
- the exact steps to reproduce the problem,
- screenshots or the full error message when possible.

For game catalog problems, broken download links, or a missing game, use
[HMM-Supported-Games](https://github.com/TaylorHyura/HMM-Supported-Games/issues) instead.
For problems with a specific mod, contact the mod's author.

Do not post API keys, passwords, or personal file paths in an issue.

## Source and contributions

The application source is not public at this time. This repository holds releases,
public documentation and issue tracking. Documentation fixes are welcome as issues or
pull requests; see [CONTRIBUTING.md](CONTRIBUTING.md) for the guidelines.

The best way to contribute right now is to improve game support in
[HMM-Supported-Games](https://github.com/TaylorHyura/HMM-Supported-Games). Adding a game
is a small JSON entry and does not need any HMM code changes. New entries and
corrections are reviewed before they are merged; read the
[catalog contribution guide](https://github.com/TaylorHyura/HMM-Supported-Games/blob/main/CONTRIBUTING.md)
first.

## Third-party and disclaimer

HMM uses [7-Zip](https://www.7-zip.org/) for archive extraction and the Nexus Mods API
when an API key is provided. Virtual deploy mode uses
[usvfs](https://github.com/ModOrganizer2/usvfs) (GPL-3.0), downloaded from its official
release on first use instead of being bundled.

Hyura Mod Manager is not affiliated with Nexus Mods, Capcom, or any game publisher.
Install mods at your own risk, and keep your `BackupFiles` folder until you are happy
with a setup.
