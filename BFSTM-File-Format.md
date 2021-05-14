## [NintendoWare](Home#nintendoware) > [Sound Files](Sound-File-Overview) > Stream File (FSTM)

This file contains stream sound data. Instead of embedding them in the [BFSAR file](BFSAR-File-Format), many games store streams sounds in a separate file. This page describes file format version `0x30000`.

| Block id | Description |
| --- | --- |
| `0x4000` | [Info block](#info-block) |
| `0x4001` | Seek block |
| `0x4002` | [Data block](#data-block) |
| `0x4003` | Region block |

## Info Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier (`INFO`) |
| 0x4 | 4 | Block size |
| 0x8 | 8 | [Reference] to stream sound info (`0x4100`) |
| 0x10 | 8 | [Reference] to track info table (`0x0101`) |
| 0x18 | 8 | [Reference] to channel info table (`0x0101`) |

## Data Block
This block contains raw stream sound data.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier (`DATA`) |
| 0x4 | 4 | Block size |
| 0x8 | | Sound data |

[references]: Sound-File-Overview#section-reference
[reference]: Sound-File-Overview#section-reference
[Item id]: Sound-File-Overview#item-id
[Item ids]: Sound-File-Overview#item-id