## [SEAD](Home#sead) > Archives (SARC)

This page describes version 0x100 of the file format.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`SARC`) |
| 0x4 | 2 | Header size (must be 0x14) |
| 0x6 | 2 | Endianness (0xFEFF=Big, 0xFFFE=Little) |
| 0x8 | 4 | Filesize |
| 0xC | 4 | Offset to data section |
| 0x10 | 2 | Version number |
| 0x12 | 2 | Padding |
| 0x14 | | [File table section](#file-table-section) |
| | | Data section |

## File Table Section
The hash multiplier is always 101 in official files.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier (`SFAT`) |
| 0x4 | 2 | Header size (must be 0xC) |
| 0x6 | 2 | Number of files (up to 0x3FFF) |
| 0x8 | 4 | Hash multiplier |
| 0xC | | [File info](#file-info) (one per file) |
| | | [Filename table section](#filename-table-section) |

### File Info
These must be sorted by filename hash, because they are looked up with a binary search algorithm.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | [Filename hash](#filename-hash) |
| 0x4 | 4 | [Filename offset](#filename-offset) (see below) |
| 0x8 | 4 | Offset into data section (start of file) |
| 0xC | 4 | Offset into data section (end of file) |

### Filename Hash
The filename hash is calculated as follows, using the hash multiplier from the [SFAT header](#file-table-header):

```python
def calculate_hash(filename, multiplier):
    hash = 0
    for byte in filename:
        hash = hash * multiplier + byte
    return hash & 0xFFFFFFFF
```

In Switch games, each byte of the filename is sign extended. This is important if the filename uses non-ascii characters.

### Filename Offset
This integer is stored as `0xAABBBBBB`. If `AA` is non-zero, then `BBBBBB` is an offset into the [filename table](#filename-table) divided by 4.

### Filename Table Section
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier (`SFNT`) |
| 0x4 | 2 | Header size (must be 8) |
| 0x6 | 2 | Padding |
| 0x8 | | Filename table |