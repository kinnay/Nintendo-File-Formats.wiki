## [Sound Files](Sound-File-Overview) > Group File (FGRP)

This file contains a group of subfiles in a [BFSAR archive](BFSAR-File-Format). When a file isn't stored in the [file block](BFSAR-File-Format#file-block) of the [BFSAR file](BFSAR-File-Format) or externally, the group files are scanned until it is found (or not found anywhere).

| Block id | Description |
| --- | --- |
| `0x5800` | [Info block](#info-block) |

## Info Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier ("INFO") |
| 0x4 | 4 | Block size |
| 0x8 | 8 | [Reference] to [wave id table](#wave-id-table) (0x0100) |
| 0x10 | 8 | [Reference] to [instrument reference table](#instrument-reference-table) (0x0101) |

### Wave ID Table
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of entries |
| 0x4 | | [Wave file ids](#wave-file-id) |

#### Wave File ID
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | [Item id] of [wave archive](BFWAR-File-Format) |
| 0x4 | 4 | Wave file index |

### Instrument Reference Table
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of entries |
| 0x4 | | [References] to [instruments](#instrument) (0x5900) |

#### Instrument
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | [Region reference](#region-reference) to [key region](#key-region) (0x5901) |

#### Key Region
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | [Region reference](#region-reference) to [velocity region](#velocity-region) (0x5902) |

#### Velocity Region
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Unknown |
| 0x4 | 4 | Flags. This field specifies which of the following fields is present. |

Every optional field takes up exactly 4 bytes (if present).

| Flag | Description |
| --- | --- |
| 0x1 | Original key |
| 0x2 | Volume |
| 0x4 | Pan |
| 0x8 | Pitch |
| 0x10 | 0x00XXYYZZ: XX = Interpolation type, YY = Key group, ZZ = Ignore note off |
| 0x200 | Offset to [reference] to adshr curve (0x0000) |

#### Adshr Curve
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Unknown |
| 0x1 | 1 | Unknown |
| 0x2 | 1 | Unknown |
| 0x3 | 1 | Unknown |
| 0x4 | 1 | Unknown |

### Region Reference
Sequence sounds can specify a region id for each note. This id specifies which region will be chosen here.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | [Reference] to region info (0x6000, 0x6001 or 0x6002) |

Type 0x6000 is stored as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | [Reference] to region |

Type 0x6001 is stored as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Region id 1 |
| 0x1 | 1 | Region id 2 |
| | | ... |
| | | Padding to align to 8 bytes |
| | 8 | [Reference] to region 1 |
| | 8 | [Reference] to region 2 |
| | | ... |

Type 0x6002 is stored as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | First region id |
| 0x1 | 1 | Last region id |
| 0x2 | 6 | Padding |
| 0x8 | | [References] to regions |

#### 
#### Region Info
| Offset | Size | Description |
| --- | --- | --- |
| 0x0

[references]: Sound-File-Overview#section-reference
[reference]: Sound-File-Overview#section-reference
[Item id]: Sound-File-Overview#item-id
[Item ids]: Sound-File-Overview#item-id