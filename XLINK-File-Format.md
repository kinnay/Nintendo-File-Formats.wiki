This format is used by .bslnk and .belnk files (sound links and effect links).

This file is structured as follows:

| Section |
| --- |
| [Header](#header) |
| [User data table](#user-data-table) |
| [Param define table](#param-define-table) |
| More stuff |

## Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | magic (`XLNK`) |
| 0x4 | 4 | dataSize |
| 0x8 | 4 | version |
| 0xC | 4 | numResParam |
| 0x10 | 4 | numResAssetParam |
| 0x14 | 4 | numResTriggerOverwriteParam |
| 0x18 | 4 | triggerOverwriteParamTablePos |
| 0x1C | 4 | localPropertyNameRefTablePos |
| 0x20 | 4 | numLocalPropertyNameRefTable |
| 0x24 | 4 | numLocalPropertyEnumNameRefTable |
| 0x28 | 4 | numDirectValueTable |
| 0x2C | 4 | numRandomTable |
| 0x30 | 4 | numCurveTable |
| 0x34 | 4 | numCurvePointTable |
| 0x38 | 4 | ? |
| 0x3C | 4 | numUser |
| 0x40 | 4 | conditionTablePos |
| 0x44 | 4 | nameTablePos |

## User Data Table
The number of entries is specified by the `numUser` field in the [header](#header).

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 bytes per entry | CRC32 hashes. These must be sorted because a binary search algorithm is used. |
| | 4 bytes per entry | Offsets |

## Param Define Table
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Size of this section |
| 0x4 | 4 | Number of user params |
| 0x8 | 4 | Number of asset params |
| 0xC | 4 | Unknown |
| 0x10 | 4 | Number of trigger params |
| 0x14 | | [User params](#param-def) |
| | | [Asset params](#param-def) |
| | | [Trigger params](#param-def) |
| | | Null-terminated strings for param names and default values |

### Param Def
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Name (offset into string table) |
| 0x4 | 4 | [Type](#param-type) |
| 0x8 | 4 | Default value |

### Param Type
| Value | Description |
| --- | --- |
| 4 | String (default value is offset into string table) |
