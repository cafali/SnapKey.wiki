# Linux Support

SnapKey does not have native Linux support. 

For instructions on running SnapKey on Linux, refer to @Dillacorn's [guide on running SnapKey on Linux](https://github.com/cafali/SnapKey/issues/4#issuecomment-2251568839).



![LINUX baner](https://github.com/user-attachments/assets/45b132af-dd76-42e3-b711-87fa56fad331)

# Guide for SnapKey on Linux! by @dillacorn

Using **Flatpak Steam** + **Flatpak steamtinkerlaunch**

# Step 1:
**INSTALL steamtinkerlaunch** <- using flatpak version
```sh
flatpak install com.valvesoftware.Steam.Utility.steamtinkerlaunch
```

# Step 2:
**Example directory:**
`/home/dillacorn/.var/app/com.valvesoftware.Steam/SnapKey`
- Create folder and place config.cfg and SnapKey.exe in a folder under the Steam directory.

# Step 3:
- Launch the game with **steamtinkerlaunch** and hit the spacebar when the launcher opens.
- Click "GAME MENU"

# Step 4:
**GUI options**
- Requestor timeout: 5 <- change to this #

# Step 5:
**MISC options**
- Check "Use custom command"
- Check "Fork custom command"
- Uncheck "Use Steam Linux Runtime with Custom Command"
- Add SnapKey.exe as executable for the custom command

# Step 6:
**Proton options**
- Selecting working proton version (for game)

# Step 7:
**Tools options**
- Enable "gamemode"

# Step 8:
- Click "SAVE AND PLAY"

Enjoy 😊

# TROUBLESHOOTING 
**game not launching?**
- **Reinstall** or [**"verify integrity of game files"**](https://help.steampowered.com/en/faqs/view/0C48-FCBD-DA71-93EB)

# **@Dillacorn: To add, this is a short rant!**
I spent at least 3 days troubleshooting and trying to get SnapKey to work on my Gamakay TK68 HE. I want to thank the developer for writing an awesome program that doesn't use AutoHotkey! 😊

I did find an AutoHotkey solution that worked, but I'd suggest avoiding that solution if possible, especially for competitive games that use anti-cheat.