## [LMS](Home#lms) > [Overview](LMS-File-Format) > Message File (MSBT)

This file is identified by the magic number `MsgStdBn`. This file contains text strings that are looked up by label.

| Type | Description |
| --- | --- |
| LBL1 | [Message labels](#message-labels) |
| TXT2 | [Message strings](#txt2-block) |
| ATR1 | [Attributes](#atr1-block) |
| TSY1 | [Text style](#tsy1-block) |

## LBL1 Block
Labels are looked up with a hash table. In official files, the hash table always has 101 slots, even if it contains only a few labels. The following hash algorithm is used:

```python
def calc_hash(label, num_slots):
    hash = 0
    for char in label:
        hash = hash * 0x492 + ord(char)
    return (hash & 0xFFFFFFFF) % num_slots
```

The LBL1 block contains the following data:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of slots |
| 0x4 | 8 per slot | [Hash table slots](#hash-table-slot) |
| | Message labels |

### Hash Table Slot
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of labels |
| 0x4 | 4 | Offset to [labels](#message-label) |

### Message Label
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Length of label string |
| 0x1 | | Label string (without null terminator) |
| | 4 | Message index |

## TXT2 Block
This block contains the actual text strings.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of messages |
| 0x4 | 4 per message | Offsets to message strings | 
| | | Null-terminated message strings |

## ATR1 Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of attributes |
| 0x4 | 4 | Bytes per attribute |
| 0x8 | | Attributes |

## TSY1 Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 per message | Style index in MSBP file |