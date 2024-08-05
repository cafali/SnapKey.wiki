SnapKey is a lightweight, open-source utility designed to enhance keyboard input management by focusing on the WASD keys. It operates from the system tray and provides a simple solution for improving the responsiveness and accuracy of these key inputs, **without engaging** with any game files.

### SnapKey Features


- **Free and Open Source:** SnapKey is available for free and its development is driven by the community, ensuring transparency and ongoing improvements.
- **Universal Keyboard Compatibility:** Works with all types of keyboards.
- **System Tray Integration:** Accessible directly from the system tray for convenience.
- **Automatic Key Release:** Automatically releases a previously held key when a new key (AD/WS) is pressed.
- **Improved Input Management:** Prevents input conflicts by managing the WASD key transitions.
- **Supports 4 keys shared across 2 groups (AD / WS)**
- **Enhanced Game Precision:** Optimizes counter-strafing movements in games for better accuracy.
- **Customizable Key Binding:** Allows key rebinding through ASCII codes specified in the configuration file.
- **Sticky Keys Feature:** Tracks the state of a pressed key, temporarily overriding it when a new key is pressed.
- **Simple Configuration:** Easy to modify key settings using a text editor and ASCII codes.
- **Linux Support Guide:** Available guide for running SnapKey on Linux systems.
- **AutoHotKey**: SnapKey does not use AutoHotkey or similar tools; its features rely solely on Windows API functions.

### SnapKey prevents simultaneous movement key conflicts (AD / WS)

- In many FPS games, pressing both the A and D keys simultaneously typically results in the game recognizing conflicting inputs. SnapKey automatically releases the previously held key when a new key input is detected. (AD / WS)

- The keys are separated into two different groups: A/D and W/S. In each group, "A" cancels out "D" and vice versa, while the same applies to "W" and "S". These groups do not interfere with each other and work separately.

### Sticky Keys

- Sticky Keys is a feature that keeps track of the state of a key you've pressed down. For example, if you 
hold down the "A" key and tap the "D" key repeatedly, each press of "D" will temporarily override 
the "A" key. When you release the "D" key, the action associated with the "A" key will resume, as 
long as you're still holding it down. The same principle applies if you start with "D" held down and 
press "A" instead. 

![Snapkey](https://github.com/user-attachments/assets/504ffa5e-50d3-4a77-9016-70f22d143cb1)

### Enhanced precision of counter-strafing

- Automatically releases a previously held key when a new key (A/D) is pressed.

<img src="https://github.com/user-attachments/assets/4453aba4-b9bc-45e8-8a80-80caad39347b" width="600" height="338" alt="STRAFE">


### SnapKey in different games

**Compatibel:**
- Counter-Strike 2 (Source 2 Engine)
- Fortnite (Unreal Engine)
- Helldivers 2 (Custom Autodesk Stingray Engine)
- Overwatch 2 (Proprietary Engine)
- Palworld (Unreal Engine)
- PUBG: BATTLEGROUNDS (Unreal Engine)
- RoboCop: Rogue City (Unreal Engine)
- Rocket League (Unreal Engine)
- Suicide Squad: Kill the Justice League (Unreal Engine)
- Valorant (Unreal Engine)

**Not Compatibel (reported by SnapKey users):** 
- Apex Legends (Source Engine)
- Black Desert (Custom Pearl Abyss Engine)
- Call of Duty MW3 (IW Engine)
- Counter-Strike 1.6 (GoldScr)
- Counter-Strike Source (Source Engine)
- Rainbows Six Siege (AnvilNext 2.0)
- Roblox (Orge Engine)

**Unknown/Not Tested:**
- Rust (Unity Engine)
- DayZ (Enfusion Engine)
- Team Fortress 2 (Source Engine)
- Minecraft (Bedrock Engine)
- Grand Theft Auto V (Rage Engine)


**Why are some games [not compatible](https://github.com/cafali/SnapKey/wiki/Troubleshoot#p1-snapkey-not-working-in-specific-games)?**
