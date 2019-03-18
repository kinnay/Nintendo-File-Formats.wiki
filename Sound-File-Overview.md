This page describes some general data structures seen in a BFSAR file and its subfiles. Each sound file is divided into one or more blocks, which are all aligned to 32 bytes.

## File Header
The header is padded with null bytes until it contains a multiple of 32 bytes.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number |
| 0x4 | 2 | Endianness (0xFEFF) |
| 0x6 | 2 | Header size |
| 0x8 | 4 | Version number |
| 0xC | 4 | Filesize |
| 0x10 | 2 | Number of blocks |
| 0x12 | 2 | Padding |
| 0x14 | | [Block references](#block-reference) |

### Block Reference
Blocks are looked up by id, so their order doesn't matter.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Type id |
| 0x2 | 2 | Padding |
| 0x4 | 4 | Offset, relative to start of file |
| 0x8 | 4 | Size |

### Section Reference
Offsets to sections within a block often have a type id as well, but in this case the order usually does matter.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Type id |
| 0x2 | 2 | Padding |
| 0x4 | 4 | Offset, relative to start of block |