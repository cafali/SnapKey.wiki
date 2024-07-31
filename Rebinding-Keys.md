# Rebinding Keys in SnapKey

If you need to rebind your keys in SnapKey, follow the steps below to adjust your `config.cfg` file accordingly.

## Steps to Rebind Keys
### Different Keyboard Layouts

- for **AZERTY** - KeyA=**81** KeyD=**68** `(Q & D)` 

![image](https://github.com/user-attachments/assets/ac282912-df5a-4453-b7d5-948e55201bcd)

- for **QWERTZ** - KeyA=**65** KeyD=**68** `(A & D)`
- for **QWERTY** - KeyA=**65** KeyD=**68** `(A & D)` 

![image](https://github.com/user-attachments/assets/12708187-f7b9-424b-a828-a424ec0a6979)


### 1. Open the Config File

- **Action**: Use any text editor to open the `config.cfg` file.
- **Location**: This file is located in the main SnapKey directory.

### 2. Find the Key Settings

- **Search for the Following Lines**:
   ```plaintext
   KeyA=65    
   KeyD=68    
   ```

![image](https://github.com/user-attachments/assets/0997d730-b955-4472-ad46-c5b1c98a3807)


### 3. Find ASCII Codes

- **Note**: The ASCII codes you need can be found in the list provided below in the `cfg` file.

![image](https://github.com/user-attachments/assets/642a47e1-9dc6-4242-b448-b316a4e954c0)


### 4. Change the Numbers

- **Instructions**: Replace the numbers with the ASCII codes of the keys you want.
   - For example, to set 'F' (ASCII 70) for `KeyA`, change `KeyA=65` to `KeyA=70`.
   - To set 'G' (ASCII 71) for `KeyD`, change `KeyD=68` to `KeyD=71`.

### 5. Your Config File Should Look Like This

- **Example Configuration (for F and G)**:
   ```plaintext
   KeyA=70
   KeyD=71
   ```

![image](https://github.com/user-attachments/assets/a77100b8-8600-4418-9483-912d3531fe6b)


### 6. Restart Required

- **Action**: After making these changes, restart SnapKey for the new key bindings to take effect.

### **Warning**

- **Important**: Do not change `KeyA=` or `KeyD=` to any other letters (e.g., `KeyF=`). You are **only allowed to modify the number** according to the **ASCII table**. Changing these labels will break the functionality of the config file, causing it to stop working.

![cfg](https://github.com/user-attachments/assets/0a39b349-3326-44f0-ac08-81052990ec96)

For further assistance or if you encounter any issues, please consult the SnapKey documentation or reach out to the support team.

### ASCII Code List

**Alphabetic Characters:**
- `A` - 65
- `B` - 66
- `C` - 67
- `D` - 68
- `E` - 69
- `F` - 70
- `G` - 71
- `H` - 72
- `I` - 73
- `J` - 74
- `K` - 75
- `L` - 76
- `M` - 77
- `N` - 78
- `O` - 79
- `P` - 80
- `Q` - 81
- `R` - 82
- `S` - 83
- `T` - 84
- `U` - 85
- `V` - 86
- `W` - 87
- `X` - 88
- `Y` - 89
- `Z` - 90

**Special Keys:**
- `SPACE` - 32
- `!` - 33
- `"` - 34
- `#` - 35
- `$` - 36
- `%` - 37
- `&` - 38
- `'` - 39
- `(` - 40
- `)` - 41
- `*` - 42
- `+` - 43
- `,` - 44
- `-` - 45
- `.` - 46
- `/` - 47
- `0` - 48
- `1` - 49
- `2` - 50
- `3` - 51
- `4` - 52
- `5` - 53
- `6` - 54
- `7` - 55
- `8` - 56
- `9` - 57
- `:` - 58
- `;` - 59
- `<` - 60
- `=` - 61
- `>` - 62
- `?` - 63
- `@` - 64
- `{` - 123
- `|` - 124
- `}` - 125
- `~` - 126
- `DEL` - 127