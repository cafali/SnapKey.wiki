# Rebinding Keys in SnapKey

If you need to rebind your keys in SnapKey, follow the steps below to adjust your `config.cfg` file accordingly.

## Steps to Rebind Keys
### Different Keyboard Layouts

- for AZERTY - Key1=81 Key2=68 / Key3=90 Key4=82 (QD / ZS)

![image](https://github.com/user-attachments/assets/e602e5c5-d08e-4c2e-90cb-6c5156b31124)

- for QWERTZ - Key1=65 Key2=68 / Key3=87 Key4=83 (AD / WS)
- for QWERTY - Key1=65 Key2=68 / Key3=87 Key4=83 (AD / WS)

![image](https://github.com/user-attachments/assets/736544fb-6c12-4776-988f-e1c4221f2f9a)


### 1. Open the Config File

- **Action**: Use any text editor to open the `config.cfg` file.
- **Location**: This file is located in the main SnapKey directory.

### 2. Find the Key Settings

- **Search for the Following Lines**:
   ```plaintext
     key1=81
     key2=68
     key3=90
     key4=82 
   ```

### 3. Find ASCII Codes

- **Note**: The ASCII codes you need can be found in the list provided below in the `cfg` file.

![image](https://github.com/user-attachments/assets/af2c530b-fc9d-4edf-add6-3a192e7a2300)


### 4. Change the Numbers

- **Instructions**: Replace the numbers with the ASCII codes of the keys you want.
   - For example, to set 'F' (ASCII 70) for `Key1`, change `Key1=65` to `Key1=70`.
   - To set 'G' (ASCII 71) for `Key2`, change `Key2=68` to `Key2=71`.

### 5. Your Config File Should Look Like This

- **Example Configuration (for F and G)**:
   ```plaintext
   Key1=70
   Key2=71
   ```

![image](https://github.com/user-attachments/assets/8d1326e7-1423-4100-a549-9156cfbc1e38)


### 6. Restart Required

- **Action**: After making these changes, restart SnapKey for the new key bindings to take effect.

### **Warning**

- **Important**: Do not change `Key1=` or `Key2=` to any other numbers (e.g., `Key5=`). You are **only allowed to modify the ASCII number** according to the **ASCII table**. Changing these labels will break the functionality of the config file, causing it to stop working.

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

**Arrow Keys:**
- `Up` - 38
- `Down` - 40
- `Left` - 37
- `Righ` - 39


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