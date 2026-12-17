# StorySwitch Desktop 2.1 guide

[Back to StorySwitch](../README.md) · [Profiles](#set-up-your-profiles) · [Mod imports](#import-a-mod) · [HUD](#install-the-hud) · [Troubleshooting](#troubleshooting)

## Verify the download

Choose one Windows download. The ZIP contains the same installer plus a short guide. GitHub’s automatically generated source archives contain the repository files.

| File | Size | What to do |
| --- | ---: | --- |
| [StorySwitch-Setup.exe](https://github.com/Piotrek-08/StorySwitch/releases/download/v2.1/StorySwitch-Setup.exe) | 24.8 MiB | Run the installer |
| [StorySwitch-Desktop-2.1.zip](https://github.com/Piotrek-08/StorySwitch/releases/download/v2.1/StorySwitch-Desktop-2.1.zip) | 21.6 MiB | Extract both files and read `START-HERE.txt` |

Open PowerShell in your download folder and run the command for your file.

```powershell
Get-FileHash .\StorySwitch-Setup.exe -Algorithm SHA256
```

```powershell
Get-FileHash .\StorySwitch-Desktop-2.1.zip -Algorithm SHA256
```

Compare every character of the hash with the matching line in [SHA256SUMS.txt](https://github.com/Piotrek-08/StorySwitch/releases/download/v2.1/SHA256SUMS.txt). Uppercase and lowercase letters are equivalent. If the values differ, stop. A match checks that the bytes agree with this release. The installer is unsigned, so Windows may display an unknown publisher warning. Only run software you trust.

## Set up your profiles

1. Close GTA and any older StorySwitch window. Run setup on **Windows 10 or 11 x64** with **.NET Framework 4.8**. Setup downloads the WebView2 SDK from Microsoft’s NuGet feed, compiles the desktop window locally and checks for the [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Open StorySwitch from Start or the desktop. It installs per user under `%LOCALAPPDATA%\Programs\StorySwitch\Desktop-2.1`. Installing the app alone leaves GTA and the HUD unchanged.
3. Back up your saves. Both profiles share them. Close Steam fully, including its tray process, Rockstar Games Launcher, Vortex, OpenIV, CodeWalker and GTA before changing profiles or files.
4. Start with a clean **Steam installation of GTA V Enhanced**. If the app already sees a Story copy, reuse it. If an existing copy is missing, check the Steam library path and select **Rescan** before creating another one.
5. For a first install, reserve space for a second full game copy plus your mods. Choose **Custom setup** for the base tools. Keep the app open while it copies the game and wait for confirmation.
6. Select **Switch to Story Mode**, review the launch instructions in the app, and start the game through Steam. StorySwitch changes the active folder. You start GTA yourself.

## Import a mod

Choose **Import mod** and select a single unencrypted ZIP, RAR or 7z file. Review the destination, skipped files and conflicts before you choose **Install to Story**. Use trusted single-player mods made for Enhanced. Imported scripts can run code on your computer.

<details>
<summary>Preview the archive picker</summary>

<img src="import.png" alt="The Import mod window with a drop area and Browse files button" width="510">

</details>

| Package | Destination or action |
| --- | --- |
| ASI plugin | Story folder |
| Most .NET scripts | `scripts` |
| Plugin with a specific folder requirement | Follow its author’s instructions |
| OIV installer, RPF edit, game asset replacement or EXE | Use a dedicated supported installer or mod card |

The importer handles up to 2 GiB compressed, 4 GiB expanded and 5,000 files. Check each mod’s dependencies separately. **Disable** stores its tracked files outside the game. **Enable** puts them back. **Uninstall** moves tracked files to recovery. Files a mod creates later may stay in place.

## Install the HUD

Open **Tools & loaders** and check the Enhanced ASI Loader, Script Hook V and ScriptHookVDotNet Enhanced. Use versions compatible with your game build. Menyoo is optional.

| Free Roam HUD card | Next step |
| --- | --- |
| **Install HUD** | Choose km/h or mph and confirm. |
| **Rebuild / Update HUD** | Close the game and launchers, then confirm. The build reuses your settings and inventory. |
| **View details** | Check the status. Enable a disabled HUD. A verified current build needs no rebuild. |

StorySwitch compiles the HUD against your installed API and runs local checks before installation. Leave the app open. Once complete, enter Story Mode free roam with the game’s HUD visible and press **I**.

<details>
<summary>Preview the HUD details panel</summary>

<img src="hud.png" alt="The app’s HUD illustration, inventory and gas station shortcuts" width="510">

</details>

### Try a store and a gas station

- **Store.** Clear any existing waypoint. Press **Shift + I**, walk to the marked counter and press **E**. Select an item with the arrow keys and press **Enter** to buy it. Press **Backspace** to close the menu. Use **I** to see your bag, then **Enter** to use an item.
- **Inventory.** Each character can carry 12 items. Your purchases persist across save slots for that character. Reloading an older save does not rewind the inventory. Fuel and needs reset when the HUD script reloads.
- **Fuel.** While driving, press **Shift + L** for a station. Stop within 5.5 metres of a working pump, tap **L** and stay still for three seconds. You pay only for missing fuel. A full refill from empty costs $100 for a car or $30 for a motorcycle.
- **Empty tank.** With limits enabled in free roam, the accelerator and brake/reverse inputs stop working. Steering and the handbrake remain available. **F9** pauses HUD effects so you can reach a pump. Press it again before refuelling.
- **Layout.** Press **F5** in free roam. Use up and down to select a setting and left and right to change it. Close with **F5** or **Backspace**. Changes save automatically.

## Return to Online

Never enter GTA Online from the modded copy. Close GTA, Steam, the Rockstar launcher and mod tools. Select **Switch to Online** and wait for success. Before launching, remove any Story-only launch options such as `-nobattleye` in Steam and verify that BattlEye is enabled in Rockstar Games Launcher. If there are unknown files, a failed check or a version mismatch, stop and resolve it first. A successful switch cannot certify that your installation is clean.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Setup cannot find WebView2 | Install the [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and rerun setup. |
| The HUD is missing | Check the HUD card, the game’s HUD visibility and **F9** in free roam. Check for another needs or fuel script. |
| The HUD build stops | Open **Activity log**. Build reports and previous DLL backups live in `%LOCALAPPDATA%\StorySwitch\HUD-Rebuild`. |
| The HUD fails after launch | Search `ScriptHookVDotNet.log` for `StorySwitch.FreeRoamHUD`. Check `scripts\StorySwitchHUD.diagnostics.log` in the active Story folder. |
| A mod conflicts or the builds differ | Read the named file in **Activity log**. Do not delete game files or force a switch. Check the game and mod versions. |
| An operation was interrupted | Keep the game closed, save the log and follow the recovery prompt. Leave markers and the move journal intact. |

If you open a public issue, share only the relevant error lines. Remove user names, folder paths, account details and private links.
