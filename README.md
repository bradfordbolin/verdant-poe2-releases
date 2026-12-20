# Verdant for Windows

[**Download Verdant-Setup.exe**](https://github.com/bradfordbolin/verdant-poe2-releases/releases/latest/download/Verdant-Setup.exe) · [Release notes](https://github.com/bradfordbolin/verdant-poe2-releases/releases/latest)

Follow Path of Exile 2 from the Riverbank into the Atlas, compare your gear with a build and check crafting odds before spending currency. Install any combination of the three modules.

**Already have Verdant?** In the Windows app, choose **Settings → Check for updates**. On 1.3.3 or later, review the changes and choose **Download and install**. After the restart, open **Settings → Manage modules**, select **Crafting Calculator** and choose **Apply changes**. Your current modules stay selected.

| Module | What you get |
| --- | --- |
| Campaign Checklist & Tracking | Campaign, Rewards, Endgame, world map icons, optional local tracking and act times |
| Character and Gear | Current gear, Mobalytics guide imports, build comparisons, Passive Tree and Atlas Passives |
| Crafting Calculator | Imported items, modifier tiers, crafting odds, currency costs and saved setups |

## Install once

1. Open **Verdant-Setup.exe** on 64-bit Windows 10 or 11. The installer requires an internet connection for a one-time download from [Node.js](https://nodejs.org/) of about 91 MB. The app uses [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Choose your modules and install. Open **Verdant** from Start. Change your selection later in **Settings → Manage modules**.
3. With the campaign module, choose **Set location**. A diamond marks a permanent bonus. Select a map icon for directions. **Essentials** keeps the route targets. **Full route** adds the optional encounters.

## Follow a character and a guide

1. For a new character, choose **Connect character → Wait for level 2** on a fresh profile before you level up. Leave Verdant open while you play the Riverbank. For an existing character, use **Find my character**. Live tracking uses the English game log. A recent Path of Building 2 character import also helps confirm bonuses and gear.
2. In **Character → Choose guide**, paste a public Mobalytics PoE 2 build link and choose **Import all stages**. Verdant uses a separate private Edge session to request the guide’s export. No character data goes to Mobalytics. If the site asks for verification, use **Download Build File** on the guide and import the ZIP in Verdant.
3. As you play, your current step opens automatically. Open any inferred step to see why it counted. Your own corrections take priority.

## Try [Crafting in 1.5.1](https://github.com/bradfordbolin/verdant-poe2-releases/releases/tag/v1.5.1)

1. Open **Crafting**. Press **Ctrl+C** over an item in the English game client, then **Ctrl+V** in Verdant. You can also choose a base or open an equipped item in Character and select **Check crafting odds**.
2. Confirm the existing rolls, select a method and choose the modifier and tier you want. **Plan a budget** shows how the odds change over several attempts with the same starting item.
3. **Compare with Craft of Exile** shows a reference result when available. Community weights are estimates. Verdant uses data from Krakenbul and the Prohibited Library and checks it against [Craft of Exile](https://beta.craftofexile.com/about?game=poe2).

## Browser, equipment and endgame

1. **Open in browser.** Choose **Settings → Open in browser** on Windows and keep the app running. Both windows share your progress, builds and gear on this PC. Choose **Settings → Return to app** to switch back.
2. **Update one item.** The game log reports your level. Gear comes from the last matching Path of Building 2 import. To update a slot between imports, hover over the equipped item in the English game client, press **Ctrl+C**, then paste in **Character → Equipment** and choose **Mark as equipped**. You can also enable the **Ctrl+Shift+F11** shortcut in Settings.
3. **Endgame.** After Act VI, follow 71 objectives across 11 quests, including the Atlas story and Conquerors. Live tracking can open directions when you arrive. Confirm kills and quest items yourself. Choose **Back to campaign** to revisit earlier rewards.

## Get updates

**On 1.3.0 or 1.3.1**, open **Settings → Check for updates**. Once the update is verified, choose **Update now** or let the 10-second countdown finish. Verdant will restart with your profiles and selected modules.

**On 1.3.3 and later**, Verdant checks at launch. Choose **See what’s new** to read the changes, then **Download and install** or **Later**. You can also check manually in Settings. No GitHub account or ZIP extraction is needed.

**Already on 1.2 or earlier?** Close Verdant and run the installer above once. Select your preferred modules. If you used the standalone browser copy, save a private backup in Profiles first and load it in the installed app.

The installer has no Windows publisher certificate, so Windows may show an unknown publisher warning. Compare its SHA-256 checksum with the one in the release notes. In-app updates use a separate Verdant signature.

## Your data

The update check contacts GitHub for published releases. Profiles and progress stay on your computer. Local tracking is optional. Keep private backups to yourself. You don't need to give Verdant a game password or login cookie.

This repository hosts Windows downloads and updates for a free community tool. Game art, names and game data © Grinding Gear Games. Calculations use [Path of Building Community for PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2). See the installed credits for sources and licenses.

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
