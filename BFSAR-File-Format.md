## [Sound Files](Sound-File-Overview) > Sound Archive (FSAR)

A BFSAR file is an archive with all kinds of sound-related files.

| Block id | Description |
| --- | --- |
| `0x2000` | [String block](#string-block) |
| `0x2001` | Info block |
| `0x2002` | File block |

## String Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Idenifier ("STRG") |
| 0x4 | 4 | Block size |
| 0x8 | 8 | [String table](#string-table) [reference] (0x2400) |
| 0x10 | 8 | [Search tree](#string-search-tree) [reference] (0x2401) |

### String Table
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of strings |
| 0x4 | | [String table entries](#string-table-entry) |

#### String Table Entry
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | String [reference] (0x1F01) |
| 0x8 | 4 | String size, including null terminator |

### String Search Tree
This is a binary search tree to efficiently find strings in the table.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Root node index |
| 0x4 | 4 | Number of nodes |
| 0x8 | | Tree nodes |

#### Search Tree Node
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | 1 if this is a leaf, 0 otherwise |
| 0x2 | 2 | Bit index in string |
| 0x4 | 4 | Left child index, go here when the bit is 0 |
| 0x8 | 4 | Right child index, go here when the bit is 1 |
| 0xC | 4 | String table index |
| 0x10 | 4 | [Item id] |

[reference]: Sound-File-Overview#section-reference
[Item id]: Sound-File-Overview#item-id