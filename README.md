# Shark Cookie’s Dalamud plugins

[**Reportingway 0.4.0 beta**](./beta/Reportingway/) · Draft player reports from chat or a player menu. [Add the separate beta feed](./beta/).

Launch FFXIV through **XIVLauncher** with Dalamud enabled. Add this repository once for both plugins. If it’s already listed, skip to step 4.

```text
https://github.com/SharkCookie17/DalamudPlugins/raw/main/repo.json
```

1. Type `/xlsettings` in chat and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste the URL into the empty field.
3. Click **+**, then **Save and Close**.
4. Type `/xlplugins`, open **All Plugins**, and search for **Glamour Lens** or **Daily Routines English Toolkit**. Click **Install** for each plugin you want.
5. Open `/glamourlens` or `/drenglish` to configure the plugin.

**Switching from a development build?** Remove any matching development plugin entry and restart FFXIV before switching to the repository version.

| Plugin | Version | Command | Download |
| --- | --- | --- | --- |
| [Glamour Lens](#glamour-lens) | 1.0.1.1 | `/glamourlens` | [Plugin ZIP](./GlamourLens-1.0.1.1.zip?raw=true) |
| [Daily Routines English Toolkit](./DailyRoutines-English/) | 3.5.0.1 | `/drenglish` | [Plugin ZIP](./DailyRoutines-English/DrEnglishBridge-3.5.0.1.zip?raw=true) |

**Daily Routines English Toolkit** requires Daily Routines installed separately. Online translation is opt-in. Changelog translation is experimental. The [Aetherial desktop installer and source](./DailyRoutines-English/DailyRoutines-English-Toolkit-v3.5-Aetherial-Icons.zip?raw=true) are also available.

---

![Glamour Lens — See beyond the glamour](banner.png)

# Glamour Lens

**Version 1.0.1.1** · Windows x64 · Dalamud API 15 · By [Shark Cookie](https://github.com/SharkCookie17)

Compare vanilla and modded appearances in **FINAL FANTASY XIV**. Click the wizard hat in **Examine** to switch looks for yourself or a nearby synced player. At **Character Selection**, choose a Penumbra collection for each character and preview your favorite outfit before logging in.

[Installation](#installation) · [Examine](#examine) · [Character selection](#character-selection) · [Commands](#commands) · [Troubleshooting](#troubleshooting)

## Installation

Glamour Lens and Daily Routines English Toolkit share this repository. If you already added it, go straight to step 4.

```text
https://github.com/SharkCookie17/DalamudPlugins/raw/main/repo.json
```

> **Already installed?** If your repository entry still uses the previous GitHub username, replace it with the URL above. If you installed the development DLL manually, remove its entry from **Dev Plugin Locations** and restart FFXIV before installing through the repository. Keep only one copy enabled.

1. Launch FFXIV through **XIVLauncher** with Dalamud enabled.
2. Type `/xlsettings` and open **Experimental → Custom Plugin Repositories**.
3. Paste the URL into the empty field, click **+**, then **Save and Close**.
4. Type `/xlplugins`, search for **Glamour Lens**, and click **Install**.
5. Open `/glamourlens` or click the plugin’s settings cog.

### Set up your appearance plugins

| Plugin | What it does |
| --- | --- |
| **Penumbra** | Loads mod files from your collections. |
| **Glamourer** | Provides the in-game appearance you can save for character selection. |
| **PlayerSync** | Enables synced previews of other players. You can examine yourself without it. |

In **Penumbra → Behavior**, turn **Use Assigned Collections in Inspect Windows** on and **Use No Mods in Inspect Windows** off.

## Examine

Examine a nearby player or type `/glamourlens self` to open your own preview. On your first inspection, a guide highlights the **wizard hat** beside the list button, below the reset arrow.

- Click the hat to **Show Vanilla**. The character keeps their in-game glamour and dyes.
- Click again to **Show Synced** for another player or **Show Local Mods** for yourself.
- If Glamour Lens cannot detect a sync, it leaves the normal Examine preview in place.

You can hide the hat, replay the guide, or switch the open preview from **Settings → Examine**.

## Character selection

### Pick a collection

Select a character and open **Login collection**. Choose a named Penumbra collection to request its modded preview. Glamour Lens remembers the choice for that character.

| Control | What happens |
| --- | --- |
| **Apply collection** | Reapplies your selection and refreshes the model. |
| **Show Vanilla** | Temporarily hides mods while keeping your selection. |
| **Show Modded** | Returns to the modded preview. |
| **Automatic** | Clears the manual selection and follows Penumbra’s usual assignments. |

The login picker uses a temporary assignment. The separate **Advanced → Assign active collection to my character** action changes Penumbra permanently and also affects normal gameplay. You can skip that step when using the picker.

### Save your in-game look

A collection determines which mod files load. A saved look determines which hairstyle and equipment the preview wears. If you use Glamourer to change your outfit, save that look too.

1. Log in and put on the appearance you want.
2. Open `/glamourlens` and select **Character Selection**.
3. To keep one favorite outfit, turn off **Auto-save my in-game look**. Leave it on to follow future changes.
4. Click **Save current look for login** and wait for confirmation before logging out.

Saved looks include character customization, hair, armor, accessories, and dyes. Weapons, glasses, body scaling, poses, and mod files are excluded. Character IDs, collection choices, and appearance data are stored locally in Dalamud settings.

## Commands

| Command | Action |
| --- | --- |
| `/glamourlens` | Open settings |
| `/glamourlens self` | Examine yourself |
| `/glamourlens toggle` | Switch the open Examine preview |
| `/glamourlens tutorial` | Replay the wizard hat guide |
| `/glamourlens retry` | Recheck the current Examine preview |
| `/glamourlens status` | Print diagnostic information |
| `/glamourlens debug` | Toggle chat diagnostics |
| `/glamourlens on` or `/glamourlens off` | Enable or disable Examine previews independently of character selection |

The original `/syncexamine` commands still work. The internal name remains `SyncExamine` to preserve existing settings.

## Troubleshooting

**My collection is selected, but the character still looks vanilla.**  
Click **Apply collection**, wait for the refresh, and check **Details**. Compare the **Login** collection with your selection. The file count covers the whole collection. Even a large collection may have no replacements for the hairstyle or gear currently displayed. If the outfit itself is wrong, save your in-game look again.

**The login panel is missing.**  
Open **Settings → Character Selection**, enable **Manage character selection** and **Show the login panel**, then click **Reset panel position**.

**The wizard hat is missing.**  
Enable **Examine previews** and **Show the wizard hat button** under **Settings → Examine**. You can also use `/glamourlens toggle` while Examine is open.

**Still stuck?**  
[Report an issue](https://github.com/SharkCookie17/DalamudPlugins/issues) with your plugin version, what you clicked, and the status message from **Details** or `/glamourlens status`. Hide private names and identifiers in screenshots.

## Version 1.0.1

This update adds **Apply collection**, checks whether Penumbra still has the selected assignment, and retries a missed or mismatched login preview once. The hotfix passed offline checks. In-game verification is still pending.

---

Glamour Lens is an independent community plugin by Shark Cookie, unaffiliated with Square Enix. Third-party tools carry account risk. Game or Penumbra updates can break native preview functions or cause crashes.
