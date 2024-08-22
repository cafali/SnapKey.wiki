### What is SnapKey?

Snapkey was designed to make this feature accessible to everyone. When this function gained popularity, it was locked behind a paywall and only available by purchasing expensive hardware or using complex, non-user-friendly scripts.

Our goal was to create a tool that is free, intuitive, and user-friendly, catering to those who prefer simple, out-of-the-box solutions without the need to configure advanced scripts or navigate non-intuitive tools.


SnapKey is a lightweight, open-source tool that operates from the system tray and is designed to track inputs from the WASD keys, without interfering with any game files. Its main role is to recognize when these keys are pressed and automatically release any previously engaged commands for them. This guarantees responsive and precise input handling. SnapKey handles the WASD keys by default and lets you rebind them to your liking via the config file.

### SnapKey Features


- **Free and Open Source:** SnapKey is available for free and its development is driven by the community, ensuring transparency and ongoing improvements.
- **Universal Keyboard Compatibility:** Works with all types of keyboards.
- **System Tray Integration:** Accessible directly from the system tray for convenience.
- **Automatic Key Release:** Automatically releases a previously held key when a new key (AD/WS) is pressed.
- **Improved Input Management:** Prevents input conflicts by managing the WASD key transitions.
- **Supports unlimited amount of keys shared across groups ( default AD / WS)**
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