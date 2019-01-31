A BFFNT file contains a font.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number ("FFNT") |
| 0x4 | 2 | Endianness |
| 0x6 | 2 | Header size (0x14) |
| 0x8 | 4 | Version number |
| 0xC | 4 | Filesize |
| 0x10 | 2 | Number of sections |
| 0x12 | 2 | Padding |
| 0x14 | | Sections |

## Info Section
Contains general information about the font.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier ("FINF") |
| 0x4 | 4 | Section size |
| 0x8 | 1 | Font type |
| 0x9 | 1 | Width |
| 0xA | 1 | Height |
| 0xB | 1 | Ascent |
| 0xC | 2 | Line feed |
| 0xE | 2 | Invalid char symbol index |
| 0x10 | 1 | Unknown |
| 0x11 | 1 | Unknown |
| 0x12 | 1 | Unknown |
| 0x13 | 1 | Character code |
| 0x14 | 4 | TGLP section offset |
| 0x18 | 4 | CWDH section offset |
| 0x1C | 4 | CMAP section offset |

## Code Map Section
Assigns symbols to a range of character codes.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier ("CMAP") |
| 0x4 | 4 | Section size |
| 0x8 | 2 | First character code |
| 0xA | 2 | Last character code |
| 0xC | 2 | Mapping type |
| 0xE | 2 | Padding |
| 0x10 | 4 | Size of mapping data |
| 0x14 | | Mapping data |

### Code Map Type 0
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | `base_index`. The first character code is mapped to `base_index`. The second is mapped to `base_index + 1`, and so on. |

### Code Map Type 1
If a symbol index is 0xFFFF it indicates an invalid character.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Symbol index of first character code |
| 0x2 | 2 | Symbol index of second character code |
| ... | ... | ... |

### Code Map Type 2
The first and last character code in the section header are ignored.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Number of entries |
| 0x2 | 2 | Character code 1 |
| 0x4 | 2 | Symbol index 1 |
| 0x6 | 2 | Character code 2 |
| 0x8 | 2 | Symbol index 2 |
| ... | ... | ... |