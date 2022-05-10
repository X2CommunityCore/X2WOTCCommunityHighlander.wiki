# Crashes at startup

First, try running the game without any mods, and then only with the Highlander. If the game crashes in either of these, follow the basic troubleshooting steps outlined at [2K Support](https://support.2k.com/hc/en-us/articles/217132417-XCOM-2-Basic-Tech-Troubleshooting). In particular, try [regenerating User Config folder](https://www.reddit.com/r/xcom2mods/wiki/mod_troubleshooting#wiki_regenerate_user_config).

If you still experience crashes after this, try the "copying files" method described in the [Log / Main Menu information](https://github.com/X2CommunityCore/X2WOTCCommunityHighlander/wiki/Troubleshooting#log--main-menu-information) section below.

Additionally, verify that you are using the most recent version of the game. The currently available Windows version on Steam will print the following two lines to the log (`%USERPROFILE%/Documents/My Games/XCOM 2 War of the Chosen/XComGame/Logs/Launch.log`):

    Init: Compiled (64-bit): Sep 13 2018 03:53:23
    -- snip --
    Init: FxsChangelist: 374751

# Other Highlander versions installed

There are a number of places where copies of the Highlander might be installed. Other Highlander copies and versions usually have one of the following (or similar) folder names:

* `1134256495` (stable workshop)
* `1796402257` (beta workshop)
* `X2WOTCCommunityHighlander` (base Highlander mod name)
* `2534737016` (Alien Hunters Highlander workshop)
* `DLC2CommunityHighlander` (Alien Hunters Highlander mod name)

These can exist in the following directories:

* `<Steam>/SteamApps/workshop/content/268500/` (Workshop folder, to remove folders from here, unsubscribe from the corresponding workshop mod. If you are not subscribed, delete for example the `1134256495` folder manually.)
* `<Steam>/SteamApps/common/XCOM 2/XCom2-WarOfTheChosen/XComGame/Mods/` (local WotC mods)
* `<Steam>/SteamApps/common/XCOM 2/XComGame/Mods/` (local vanilla mods, unlikely to house WotC mods, but possible)

To completely remove the Highlander, make sure none of these directories contain any of the aforementioned folder names.

Finally, the `%USERPROFILE%/Documents/My Games/XCOM2 War of the Chosen/XComGame/CookedPCConsole` directoy may contain `.upk` files directly. Remove them too.

# Log / Main Menu information

A copy of all the information can be found in the log file at `%USERPROFILE%/Documents/My Games/XCOM 2 War of the Chosen/XComGame/Logs/Launch.log`.

With the Highlander installed, the main menu should show an `X2WOTCCommunityHighlander v1.17.0` (version may vary) text in the lower right corner. If this text does not appear, the Highlander is not enabled in the mod launcher.

![Example tooltip with common error conditions](https://user-images.githubusercontent.com/14299449/50530175-81aa4700-0afb-11e9-8586-eba1aae1f612.png)

If the text shows something other than a version number behind the `X2WOTCCommunityHighlander` (like `WARNINGS` or `ERRORS`), mouse-over the text and read the tooltip. If there are version mismatches (i.e. one component shows `1.17.0` and the other shows `1.18.0`), other Highlander versions might be installed. To fix this, follow [Other Highlander versions installed](#other-highlander-versions-installed). If the issue persists, try unsubscribing and re-subscribing.

If a component is marked as `REQUIRED - NOT FOUND`, it means that some replacements haven't loaded correctly. There are two common causes:


* Another mod provides its own XComGame replacement. These mods will conflict and only one of them can be enabled at a given time.
* The game failed to load the XComGame replacement. Both Steam Family Sharing and a missing internet connection have been reported to cause this.

The latter problem has been reported to be circumvented by copying all files from

`<Steam>\SteamApps\workshop\content\268500\1134256495\CookedPCConsole\`

or your respective installation location to

`%USERPROFILE%\Documents\My Games\XCOM2 War of the Chosen\XComGame\CookedPCConsole\`

Please note that after doing this, removing the X2WOTCCommunityHighlander requires you to remove the files you copied manually.

If this still doesn't work, and you have confirmed that it's not another mod interfering, please file an issue.

# Local installation not working

If you install the Highlander as a local mod, it needs to be placed in `steamapps\common\XCOM 2\XCom2-WarOfTheChosen\XComGame\Mods\`. The game will not load XComGame replacement from other folders

# Alien Hunters and Highlander

If you have the **Alien Hunters DLC**, and you are using Highlander of version 1.22 or higher, then you should also install the [**[WOTC] Alien Hunters Community Highlander**](https://steamcommunity.com/sharedfiles/filedetails/?id=1796402257) plugin.

Do not install this plugin if you do not have the Alien Hunters DLC, otherwise you may experience game breaking issues. You may also see an empty popup window from time to time.