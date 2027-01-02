# Daily Routines English Toolkit · v3.5

Manage English translations for Daily Routines in game. Bundled translations work offline, and you can enable online translation for missing text.

**Install Daily Routines separately first.** Use one installation method. Disable any development copy of the toolkit before installing through Dalamud.

## Install through Dalamud

Launch FFXIV through **XIVLauncher** with Dalamud enabled. Add this repository once for both plugins. If it’s already listed, skip to step 4.

```text
https://github.com/SharkCookie17/DalamudPlugins/raw/main/repo.json
```

1. Type `/xlsettings` in chat and open **Experimental**.
2. Under **Custom Plugin Repositories**, paste the URL into the empty field.
3. Click **+**, then **Save and Close**.
4. Type `/xlplugins`, open **All Plugins**, and search for **Daily Routines English Toolkit**. Click **Install**.
5. Type `/drenglish` to check the toolkit’s status and manage translations.

If you installed through Dalamud, you can skip the Windows installer below.

[Compiled plugin ZIP](./DrEnglishBridge-3.5.0.1.zip?raw=true) · [All plugins](../)

The plugin was compiled against Dalamud 15.0.5.0. Catalog tests passed for 3,030 entries and 335 supplemental corrections. In-game behavior is unverified.

## Alternative Windows installer and source

[Download the Windows toolkit](./DailyRoutines-English-Toolkit-v3.5-Aetherial-Icons.zip?raw=true)

The desktop toolkit adds English translations to Daily Routines and includes a themed desktop installer. The ZIP contains source and build scripts. The installer builds the plugin locally using your installed Dalamud files.

### Install or update with the Windows installer

1. Install the [x64 .NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) and extract the full ZIP.
2. Disable Daily Routines and DrEnglishBridge in every running FFXIV session.
3. Run `Setup.cmd` and choose **Repair / modern**, or run `Install-Bridge.cmd` directly.
4. Wait for verification. If this is your first install, add the DLL path printed by the installer to **/xlsettings → Experimental → Dev Plugin Locations**.
5. Enable the English Toolkit, then Daily Routines. Open `/drenglish` to check status.

## Translation and privacy

Bundled catalogs and saved corrections work locally. With online translation enabled, missing text goes to MyMemory. The separate presentation option can include custom labels and changelog text. If MyMemory pauses, the toolkit tries a separately installed LibreTranslate server at `127.0.0.1:5000`.

Changelog support is experimental. Windows installation, provider fallback and live rendering have not been verified for this build. The archive's original README still has an older version heading. The plugin manifest and build scripts identify v3.5.
