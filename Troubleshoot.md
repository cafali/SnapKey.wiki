### Troubleshooting Guide for Key Configuration Issues

If you're experiencing issues with key mappings in your SnapKey setup, follow this guide to identify and resolve the problem.

---

#### 1. **Verify Configuration File Parameters**

**Check Key Assignments:**
Ensure the keys are set up correctly in your `cfg` file. By default:
- `keyA=65` (corresponds to the ASCII value for 'A')
- `keyD=68` (corresponds to the ASCII value for 'D')

Make sure these values align with the ASCII table in your configuration file.

![ASCII Table](https://github.com/user-attachments/assets/07998a31-a9f9-4c77-a7bf-0200f7c0bb61)

**Adjust Based on Keyboard Layout:**
- **QWERTZ and QWERTY Layouts:** These should work with the default values provided.
- **AZERTY Layout:** Adjust `keyA` and `keyD` values according to the AZERTY layout.

---

#### 2. **Replace the Configuration File**

**Download a Fresh Config File:**
If adjusting the values doesn’t resolve the issue, download the default configuration file again:
- [Download vanilla config.cfg](https://github.com/cafali/SnapKey/blob/main/config.cfg)

**Replace Existing File:**
Replace your current `config.cfg` file in the SnapKey directory with the downloaded file.

---

#### 3. **Reset to Default Configuration (Version 1.1.6 and Later)**

Since version **1.1.6**, you can easily restore the default configuration by following these steps:
1. **Delete the Config File:**
   - Locate and delete the `config.cfg` file from the SnapKey directory.
   
2. **Restart SnapKey:**
   - Launch `SnapKey.exe`, and a new default `config.cfg` file will be automatically created.

---

#### 4. **Test Your Setup**

**Online Testing:**
Test your configuration online to ensure the keys work as expected:
- [MultiKeyDisplay Online Tool](https://drakeirving.github.io/MultiKeyDisplay/)

**Refer to Similar Issues:**
Check out similar issues discussed in the repository for additional insights:
- [Issue #9](https://github.com/cafali/SnapKey/issues/9)

---

#### 5. **Keyboard Layout Check**

**Identify Your Layout:**
Confirm the keyboard layout you’re using:
- **QWERTZ and QWERTY:** These layouts should not require additional configuration.
- **AZERTY:** Requires specific adjustments in the configuration file.

---

### Rebind Keys

To rebind your keys, follow these steps:

1. **Open the Config File:**
   Use any text editor to open the `config.cfg` file, located in the main SnapKey directory.

2. **Find the Key Settings:**
   Look for these lines:
   ```plaintext
   KeyA=65    (A is 65 in ASCII)
   KeyD=68    (D is 68 in ASCII)
   ```

3. **Find ASCII Codes:**
   The ASCII codes you need can be found in the list provided below in the `cfg` file.

4. **Change the Numbers:**
   Replace the numbers with the ASCII codes of the keys you want:
   - For example, to set 'F' (ASCII 70) for `KeyA`, change `KeyA=65` to `KeyA=70`.
   - To set 'G' (ASCII 71) for `KeyD`, change `KeyD=68` to `KeyD=71`.

5. **Your Config File Should Look Like This:**
   ```plaintext
   KeyA=70
   KeyD=71
   ```

6. **Restart Required:**
   After making these changes, restart SnapKey for the new key bindings to take effect.

**Warning:** Do not change `KeyA=` or `KeyD=` to any other letters, for example, `KeyF=`. You are **only allowed to modify the number** according to the **ASCII table**. Changing these labels will break the functionality of the config file, causing it to stop working.

![cfg](https://github.com/user-attachments/assets/0a39b349-3326-44f0-ac08-81052990ec96)

---

If you follow these steps and the issue persists, consider reaching out to the support team or community forums for further assistance.