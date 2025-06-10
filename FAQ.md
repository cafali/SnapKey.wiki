
![FAQSnapKey](https://github.com/user-attachments/assets/4535d002-4e62-44a0-b07f-ab6d53b8b1c9)


## SnapKey FAQ

### **Is SnapKey compatible with my keyboard?**

**A:** SnapKey operates at the software level, it works with any keyboard.

---

### **How do I install and configure SnapKey on my system?**

**A:** The setup is easy and straightforward. Please refer to [SnapKey Setup Guide](https://github.com/cafali/SnapKey/wiki/Setup)

---

### **What if game developers start banning this option in games? Will you try to bypass it?**

**A:** No, SnapKey was not created to be a cheating software. 
We respect the decisions of game developers and will not attempt to bypass any restrictions or risk players getting banned.

---

### **Is SnapKey engaging with any game files?**

**A:** 
No, SnapKey does not engage with game files. Here's a detailed breakdown of why this is the case:

1. Keyboard Hooks and Input Handling:
SnapKey uses a low-level keyboard hook (WH_KEYBOARD_LL) to intercept and modify keyboard input at the operating system level.
These hooks monitor and potentially modify keyboard events (like key presses and releases) before they reach any application, including games.
This means SnapKey operates at the level of the operating system's input system, not within the game's files or processes.

2. Simulated Inputs:
The SendKey function simulates key presses using the Windows SendInput API. This is again an OS-level feature that affects how input is delivered to applications, including games.
This simulation does not involve accessing or modifying game files. It simply sends key events to the OS, which propagates them to the active application (like a game).

3. Config File Management:
SnapKey manages its own configuration files (config.cfg, backup.snapkey) to set up and restore key bindings.
No game-related files are read, modified, or interacted with in this process.
4. Anti-Cheat Implications:
While SnapKey does not directly modify game files, its behavior (intercepting and simulating keyboard input) might still trigger scrutiny from anti-cheat systems used by games. These systems monitor for software that alters or automates input as part of their security protocols.

SnapKey's keyboard hook functionality is purely focused on intercepting and modifying input at the operating system level. It does not engage with game files or processes. However, its interaction with input may indirectly affect games by altering the way they receive and process input events.

---

### **Does SnapKey require an internet connection?**

**A:** No, SnapKey does not require an active internet connection to function. It operates locally on your system.

---

### **Does SnapKey collect any user data?**

**A:** No, SnapKey does not collect any user/device/usage data. It is designed solely to manage keyboard inputs without tracking or storing any information.

---


### **How do I check SnapKey version?**

**A:** To check the version of SnapKey you are using:

- Right-click on the SnapKey tray icon and select "Version Info."

---

### **How can I uninstall/remove SnapKey?**

**A:** To uninstall SnapKey:

**v1.2.7 and above:**
1. **Uninstall SnapKey** via the Control Panel, the Windows Settings app, or by running the uninstaller located in the SnapKey folder.

**1.2.6 and below:**
1. **Locate SnapKey Folder**: Find the folder where SnapKey is installed.
2. **Delete Files**: Delete the entire folder, including the `SnapKey.exe` file and any associated files.

---

### **Where can I update SnapKey?**

**A:** To update SnapKey, visit the [Release section on GitHub](https://github.com/cafali/SnapKey/releases) for the latest versions and updates.

---






