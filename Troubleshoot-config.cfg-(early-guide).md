- **Rebind Keys**
--------------------------------------------------------------------------------------------------
To rebind your keys, follow these steps:

1. **Open the Config File**: Use any text editor to open the **config.cfg** file, which is located in the main SnapKey directory.

2. **Find the Key Settings**: Look for these lines:
   ```
   KeyA=65    (A is 65 in ASCII)
   KeyD=68    (D is 68 in ASCII)
   ```

3. **Find ASCII Codes**: The ASCII codes you need can be found in the list provided **below** in the **cfg file**.

4. **Change the Numbers**: Replace the numbers with the ASCII codes of the keys you want:
   - For example, to set 'F' (ASCII 70) for KeyA, change `KeyA=65` to `KeyA=70`.
   - To set 'G' (ASCII 71) for KeyD, change `KeyD=68` to `KeyD=71`.

5. **Your Config File Should Look Like This**:
   ```
   KeyA=70
   KeyD=71
   ```

6. **Restart Required**: After making these changes, restart Snapkey for the new key bindings to take effect.

**Warning**: Do not change `KeyA=` or `KeyD=` to any other letters, for example `KeyF=`. You are **only allowed to modify the number** according to the **ASCII table**. Changing these labels will break the functionality of the config file, causing it to stop working.

![cfg](https://github.com/user-attachments/assets/0a39b349-3326-44f0-ac08-81052990ec96)