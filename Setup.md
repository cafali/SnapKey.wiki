### How to Set Up SnapKey

Setting up SnapKey is straightforward. Follow these steps to get started:

#### 1. **Download and Install SnapKey**

1. **Download SnapKey:**
   - Visit the [SnapKey GitHub Releases Page](https://github.com/cafali/SnapKey/releases) and download the latest version of SnapKey.

2. **Extract SnapKey:**
   - Extract the downloaded ZIP file to a location of your choice.
   - Inside the extracted folder, locate and run the executable file (`SnapKey.exe` for Windows).

#### 2. **Launch SnapKey**

1. **Open SnapKey:**
   - Double-click the SnapKey executable (`SnapKey.exe`) to start the application.
   - SnapKey will appear in your system tray.

   ![Launch SnapKey](https://github.com/user-attachments/assets/b420fe49-bd7d-432d-a68f-1e66f468a648)

2. **Verify Operation:**
   - Ensure that the SnapKey icon is visible in the system tray, indicating that the application is running.

   ![System Tray Icon](https://github.com/user-attachments/assets/26c08735-76f2-4bc0-aa75-44c9a866b453)

#### 3. **Configure SnapKey (Optional)**

1. **Locate the Config File:**
   - Open the SnapKey directory and find the `config.cfg` file. This file contains the key binding settings.

2. **Edit Key Bindings:**
   - Open `config.cfg` with a text editor (e.g., Notepad).
   - Modify the key bindings by changing the ASCII codes for `KeyA` and `KeyD` if needed. For example:
     ```
     KeyA=65    (A is 65 in ASCII)
     KeyD=68    (D is 68 in ASCII)
     ```
   - To rebind keys, replace `65` and `68` with the ASCII codes of your preferred keys. For example, to set 'F' (ASCII 70) for KeyA and 'G' (ASCII 71) for KeyD:
     ```
     KeyA=70
     KeyD=71
     ```

3. **Save Changes:**
   - Save the changes in the `config.cfg` file.

4. **Restart SnapKey:**
   - For the new key bindings to take effect, restart SnapKey. Right-click the SnapKey icon in the system tray and select "Exit SnapKey," then relaunch the application.

   ![Exit SnapKey](https://github.com/user-attachments/assets/d9266b0c-75f0-4c07-9d55-4924a2515b82)

#### 4. **Using SnapKey**

1. **Verify Key Management:**
   - Test the functionality by holding down one key (e.g., "A") and pressing the other (e.g., "D"). SnapKey should automatically release the first key and only keep the second key active.

2. **Check Sticky Keys Feature:**
   - Test Sticky Keys by holding one key (e.g., "A") and tapping the other key (e.g., "D"). Each press of "D" should temporarily override "A" while it's held down.

#### 5. **Close SnapKey**

1. **Exit SnapKey:**
   - To close SnapKey, right-click the SnapKey icon in the system tray and select "Exit SnapKey."

   ![Exit SnapKey](https://github.com/user-attachments/assets/d9266b0c-75f0-4c07-9d55-4924a2515b82)

#### **Linux Support**

SnapKey does not have native Linux support. For instructions on running SnapKey on Linux, refer to @Dillacorn's [guide on running SnapKey on Linux](https://github.com/cafali/SnapKey/issues/4#issuecomment-2251568839).

By following these steps, you can effectively set up and customize SnapKey to enhance your keyboard input experience.