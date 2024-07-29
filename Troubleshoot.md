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
AZERTY - KeyA=81 KeyD=68

QWERTZ - KeyA=65 KeyD=68

QWERTY - KeyA=65 KeyD=68

---

#### **Replace the Configuration File**
---
**Download a Fresh Config File:**
If adjusting the values doesn’t resolve the issue, download the default configuration file again:
- [Download vanilla config.cfg](https://github.com/cafali/SnapKey/blob/main/config.cfg)

**Replace Existing File:**
Replace your current `config.cfg` file in the SnapKey directory with the downloaded file.

---

#### 1. **Reset to Default Configuration (Version 1.1.6 and Later)**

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