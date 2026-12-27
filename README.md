![Glamour Lens banner](banner.png)

# Glamour Lens

*See beyond the glamour.*

**Version 1.0.1 · By Shark Cookie · Dalamud API 15**

Glamour Lens lets you compare vanilla and modded looks in FINAL FANTASY XIV. Click the wizard hat in Examine to switch views for yourself or a nearby synced player. At character selection, choose a Penumbra collection for each character and preview a saved in-game outfit before you log in.

## Install through Dalamud

Use XIVLauncher with Dalamud enabled. If you used the developer build, remove its DLL entry from Dev Plugin Locations and restart the game before installing this copy.

1. Type `/xlsettings` in FFXIV.
2. Open **Experimental** and find **Custom Plugin Repositories**.
3. Paste the following URL into the empty field.

   ```text
   https://raw.githubusercontent.com/SharkCookie17/Glamour-Lens/main/repo.json
   ```

4. Click **+**, then **Save and Close**.
5. Open `/xlplugins`, search for **Glamour Lens**, and click **Install**.
6. Type `/glamourlens` to open settings.

## First use

Keep **Penumbra** and **Glamourer** enabled for your own look. **PlayerSync** is needed for synced previews of other players. In Penumbra Behavior, enable **Use Assigned Collections in Inspect Windows** and disable **Use No Mods in Inspect Windows**.

- **Examine** a nearby synced player or run `/glamourlens self`. Use the wizard hat below the reset arrow to switch views. Players without a detected sync keep the normal Examine preview.
- **Save your look** under Character Selection in settings. Turn off auto-save if you want to keep a particular outfit. Saved looks include customization, hair, armor, accessories and dyes. They exclude weapons, glasses, body scaling, poses and mod files.
- **Choose a login collection** at character selection. Select your character, pick a collection and click **Apply collection** if needed. **Show Vanilla** keeps your choice. **Automatic** clears the manual override. There is no need to create a permanent assignment.

## Commands

| Command | Action |
| --- | --- |
| `/glamourlens` | Open settings |
| `/glamourlens self` | Examine yourself |
| `/glamourlens toggle` | Switch the open Examine preview |
| `/glamourlens tutorial` | Replay the wizard hat guide |
| `/glamourlens status` | Print diagnostic information |

Existing `/syncexamine` commands still work. The plugin keeps the internal name `SyncExamine` for compatibility.

## Troubleshooting

If the login preview stays vanilla, open **Details** and check the actual collection and file count. Check that the selected collection has enabled replacements for the equipment or hair you are wearing. The login hotfix has passed offline checks and still needs in-game verification.

Glamour Lens stores character IDs, collection choices and saved appearances locally in Dalamud settings. The login picker uses temporary Penumbra assignments. The separate Advanced assignment option makes a persistent change in Penumbra. Native preview functions can break after updates. Third-party tools carry account risk. This independent plugin is unaffiliated with Square Enix.
