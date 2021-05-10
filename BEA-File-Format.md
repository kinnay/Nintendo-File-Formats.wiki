## [NW4F](Home#nw4f) > Bezel Archive (BEA)

This is an archive format used by the Bezel engine.

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | Magic number ("SCNE") |
| 0x8 | 1 | Micro version |
| 0x9 | 1 | Minor version |
| 0xA | 2 | Major version |
| 0xC | 2 | Endianness (0xFEFF=Big, 0xFFFE=Little) |
| 0xE | 1 | Alignment |
| 0xF | 1 | Address size |
| 0x10 | 4 | Filename offset |
| 0x14 | 2 | Flags:<br>1 - Is relocated |
| 0x16 | 2 | First block offset |
| 0x18 | 4 | Relocation table offset |
| 0x1C | 4 | Filesize without subfiles |

## Block Header
The block size is usually the same as the offset to the next block.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Block type |
| 0x4 | 4 | Offset to next block |
| 0x8 | 4 | Block size |
| 0xC | 4 | Padding |

## String Pool
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 16 | [Block header](#block-header) (`_STR`) |
| 0x10 | 4 | String count |
| 0x14 | | Strings |

### String
Every string is null-terminated. If the string contains an odd number of bytes, an additional null byte is added such that the size field of the next string is aligned.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Size without null terminator |
| 0x2 | | Null-terminated string |