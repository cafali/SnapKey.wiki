## Config File

Managing your configuration file might help. Follow these steps:

---
### SOLUTION 1: **Download and Replace Configuration File**

**Download a Fresh Config File:**
If changes to key values don’t resolve the issue, download the default configuration file:
- [Download vanilla config.cfg](https://github.com/cafali/SnapKey/blob/main/config.cfg)

**Replace Existing File:**
Replace the current `config.cfg` file in the SnapKey directory with the downloaded one.

---

### SOLUTION 2: **Reset to Default Configuration (Version 1.1.6 and Later)**

For versions **1.1.6** and later, you can reset to the default configuration as follows:

1. **Delete Config File:**
   - Remove the `config.cfg` file from the SnapKey directory.
   
    ![image](https://github.com/user-attachments/assets/1ad2c24d-7bb9-4b81-b0cd-9f347ac3d3f6)


2. **Restart SnapKey:**
   - Launch `SnapKey.exe`. A new default `config.cfg` file will be automatically created.

     
![image](https://github.com/user-attachments/assets/e97bcfc1-2851-420b-b0c5-bd08ffe7b9ee)


---

## Key Configuration Issues

If you're experiencing issues with key mappings in your SnapKey setup, follow this guide to identify and resolve the problem.

---

### 1. **Verify Key Assignments**

**Check Key Assignments:**
Ensure your keys are correctly set in the configuration file. By default:
- `keyA=65` (maps to ASCII value 'A')
- `keyD=68` (maps to ASCII value 'D')

Verify these values match the ASCII table in your configuration file.

![ASCII Table](https://github.com/user-attachments/assets/07998a31-a9f9-4c77-a7bf-0200f7c0bb61)

**Adjust Based on Keyboard Layout:**
- **QWERTZ and QWERTY Layouts:** Default values should work.
- **AZERTY Layout:** Update `keyA` and `keyD` values as follows:
  
  - AZERTY: `keyA=81`, `keyD=68`
  - QWERTZ/QWERTY: `keyA=65`, `keyD=68`

---

### 2. **Test Your Setup**

**Online Testing:**
Verify your key configuration with:
- [MultiKeyDisplay Online Tool](https://drakeirving.github.io/MultiKeyDisplay/)

**Explore Similar Issues:**
For more insights, check:
- [Issue #9](https://github.com/cafali/SnapKey/issues/9)

---

### 3. **Verify Keyboard Layout**

**Confirm Layout:**
Ensure your keyboard layout matches:
- **QWERTZ/QWERTY:** Generally, no additional configuration needed.
- **AZERTY:** Requires specific adjustments in the configuration file.

---

By following this structured approach, you can troubleshoot key mapping issues and manage your configuration file effectively.

---

## Error Codes & Notifications

**Error: Failed to Restore Config from Backup**

- **Issue**: Either the `meta` folder is missing or the `snapkey.backup` file is missing from the `meta` folder.
- **Solution**: 
  - Download the original `backup.snapkey` file from [this link](https://github.com/cafali/SnapKey/blob/main/meta/backup.snapkey).
  - Place the file in the `meta` folder. If the `meta` folder does not exist, create it in the main SnapKey directory.

![image](https://github.com/user-attachments/assets/e31ae66b-d473-474b-9bbe-c1c34abf9d6b)

