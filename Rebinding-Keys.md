# Rebinding Keys in SnapKey

If you need to rebind your keys in SnapKey, follow the steps below to adjust your `config.cfg` file accordingly.

## Steps to Rebind Keys

### 1. Open the Config File

- **Action**: Use any text editor to open the `config.cfg` file.
- **Location**: This file is located in the main SnapKey directory.

### 2. Find the Key Settings

- **Search for the Following Lines**:
   ```plaintext
   KeyA=65    (A is 65 in ASCII)
   KeyD=68    (D is 68 in ASCII)
   ```

### 3. Find ASCII Codes

- **Note**: The ASCII codes you need can be found in the list provided below in the `cfg` file.

### 4. Change the Numbers

- **Instructions**: Replace the numbers with the ASCII codes of the keys you want.
   - For example, to set 'F' (ASCII 70) for `KeyA`, change `KeyA=65` to `KeyA=70`.
   - To set 'G' (ASCII 71) for `KeyD`, change `KeyD=68` to `KeyD=71`.

### 5. Your Config File Should Look Like This

- **Example Configuration**:
   ```plaintext
   KeyA=70
   KeyD=71
   ```

### 6. Restart Required

- **Action**: After making these changes, restart SnapKey for the new key bindings to take effect.

### **Warning**

- **Important**: Do not change `KeyA=` or `KeyD=` to any other letters (e.g., `KeyF=`). You are **only allowed to modify the number** according to the **ASCII table**. Changing these labels will break the functionality of the config file, causing it to stop working.

![cfg](https://github.com/user-attachments/assets/0a39b349-3326-44f0-ac08-81052990ec96)

For further assistance or if you encounter any issues, please consult the SnapKey documentation or reach out to the support team.