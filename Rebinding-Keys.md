# Rebinding Keys in SnapKey

If you need to rebind your keys in SnapKey, follow the steps below to adjust your `config.cfg` file accordingly.

![Groups](https://github.com/user-attachments/assets/4cbd96e4-37b5-46ce-bcdf-1fc9f2400fe6)

## Steps to Rebind Keys

### 1. Open the Config File

- **Action**: Select "Rebind Keys" or use any text editor and open the `config.cfg` file.

![image](https://github.com/user-attachments/assets/78b01ec9-a7d1-4feb-a3f8-4685a07de86f)

- **Location**: This file is located in the main SnapKey directory.

### 2. Find the Key Settings

- **Search for the Following Lines**:
```plaintext
[Group]
key1=81
key2=68

[Group]
key3=83
key4=87
```

### 3. Find ASCII Codes

- **Note**: The ASCII codes you need can be found in the list provided below in the `cfg` file.

![image](https://github.com/user-attachments/assets/c43ab69b-dc40-4055-bacd-5aefcd73af65)


### 4. Change the Numbers

- **Instructions**: Replace the numbers with the ASCII codes of the keys you want.
   - For example, to set 'F' (ASCII 70) for `Key1`, change `Key1=65` to `Key1=70`.
   - To set 'G' (ASCII 71) for `Key2`, change `Key2=68` to `Key2=71`.

### 5. Your Config File Should Look Like This

- **Example Configuration (for F and G)**:
   ```plaintext
   [Group]
   Key1=70
   Key2=71
   ```


### 6. Restart Required

- **Action**: After making these changes, restart SnapKey for the new key bindings to take effect.

# Different Keyboard Layouts


- for AZERTY (QD / SZ) (81-68 | 83-90)
```
[Group]
Key1=81 
Key2=68

[Group]
Key3=83 
Key4=90
```


- for QWERTZ (AD / SW) (65-68 | 83-87)  
```
[Group]
Key1=65 
Key2=68

[Group]
Key3=83 
Key4=87
```
- for QWERTY (AD / SW) (65-68 | 83-87)
```
[Group]
Key1=65 
Key2=68

[Group]
Key3=83 
Key4=87
```
- for COLEMAK (AS / RW) (65-83 | 82-87) 
```
[Group]
Key1=65 
Key2=83

[Group]
Key3=82 
Key4=87
```


# Managing Key Groups

### Multi-Key Group Setup 

```
[Group]
Key1=70
Key2=71
Key3=44
Key4=59
Key5=...
Key6=...
  
[Group]
Key1=...
Key2=...
Key3=...
Key4=...
Key5=...
Key6=...
```

### Multi-Group Setup 

```
[Group]
Key1=70
Key2=71
  
[Group]
Key3=83
Key4=87

[Group]
Key5=...
Key6=...
  
[Group]
Key7=...
Key9=...
```

# ASCII Code List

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
- `Right` - 39


**Special Keys:**
- `BACKSPACE` - 8
- `SHIFT` - 16
- `CONTROL` - 17
- `ALT` - 18
- `ESC` - 27
- `SPACE` - 32
- `DEL` - 46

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

[More Keys](https://www.toptal.com/developers/keycode)