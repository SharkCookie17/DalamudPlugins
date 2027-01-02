![Reportingway by Shark Cookie](./banner.jpg)

# Reportingway

**Smarter reporting. Less typing. More adventuring.**

**Beta 0.4.0** · Windows x64 · Dalamud API 15 · English Support Desk

Right-click a character or their name in chat to draft a player report. Reportingway records the home world, time, time zone and location, then helps you select the relevant messages. You decide what to include and whether to submit it in Support Desk.

[Install](#install) · [Plugin ZIP](./Reportingway-0.4.0.zip?raw=true) · [Source and tests](./Reportingway-0.4.0-Source.zip?raw=true) · [SHA-256 checksums](./SHA256SUMS.txt) · [Report a bug](https://github.com/SharkCookie17/DalamudPlugins/issues/new)

## Install

**Upgrading from Report Lens**  Reportingway has a new plugin identity. Disable Report Lens in `/xlplugins` and remove the old `ReportLens.dll` entry from **Dev Plugin Locations**. If you added a folder, move the old DLL out of that folder. Restart FFXIV or rescan development plugins to avoid duplicate menu actions.

1. Open `/xlsettings` and select **Experimental**.
2. Add this URL under **Custom Plugin Repositories**. Click **+**, then **Save and Close**.

```text
https://raw.githubusercontent.com/SharkCookie17/DalamudPlugins/main/beta/repo.json
```

3. Open `/xlplugins` and search **All Plugins** for **Reportingway**. Install version `0.4.0.0`.
4. Type `/rway` or `/reportingway` to open the panel or resume a draft.

If you already added the beta feed, refresh the plugin list. For a manual install, use the instructions in `README.txt` in the plugin ZIP. Choose one installation method.

## Start a report

Right-click a player or a sender in chat. In Chat 2, look under **Integrations**.

- **Report Harassment** opens a draft directly.
- **Report other offense...** opens a searchable list of 37 categories. Each category suggests details to include. Most route to Report Harassment or Report Cheating. RMT advertisements use the original chat menu, with instructions in the panel.

## Review your draft

![Reportingway report tab with three sample chat messages](./preview.png)

*Offline preview with fictional chat. The font and scale follow your Dalamud settings.*

| Tab | What to check |
| --- | --- |
| **Report** | Verify the character and home world. The time and location come from the click. Adjust them for an earlier incident and describe what happened. |
| **Chat log** | Check the matched line or choose messages from the same player. **Refresh** keeps the original report time. Select **Done** or **Continue without a quote**. |
| **Preview** | Read the title and full body. Use **Copy title** and **Copy report** if you need to paste them manually. |

<details>
<summary>View the chat selection panel</summary>

![Selecting a chat message in Reportingway](./chat.png)

</details>

Selecting a different message rebuilds the comments and chat channel. Make any manual edits to those fields after selecting quotes.

## Fill in game

Reportingway can open the English Support Desk and fill a recognized unused report template. After editing your draft, click **Fill in game** to update the form. If the game already contains unfamiliar text, compare both versions before choosing **Replace body** or **Keep existing text**. A custom title stays in place.

Review the final text in Support Desk. **Only you can submit it.** Closing Reportingway keeps the current draft. **Discard** clears the plugin draft. Text already copied to the clipboard or game stays there.

## Privacy and beta testing

Recent chat is held in memory for up to 15 minutes. The plugin also checks the loaded character's recent game log when you start a report or refresh. An active draft and its messages remain available until replaced, discarded, logout or unload. Reportingway writes no chat files and sends no reports to an external service.

The plugin was built and tested offline against Dalamud 15.0.5.0. Live game behavior still needs verification. To test, use harmless sample chat, confirm the form contents, then close it without submitting. Remove private details from bug reports.

This is an unofficial third-party plugin unaffiliated with Square Enix. Review [Square Enix’s third-party tool policy](https://na.finalfantasyxiv.com/lodestone/topics/detail/36c4d699763603fadd2e61482b0c5d56cb2e4547) before use.

**Developed by Shark Cookie with AI-assisted development.**
