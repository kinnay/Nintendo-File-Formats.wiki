## [Sound Files](Sound-File-Overview) > Sequence Sound (FSEQ)

This file contains a sequence sound. A sequence sound specifies which notes should be played at what time using instruments from a [bank file](BFBNK-File-Format).

| Block id | Description |
| --- | --- |
| `0x5000` | [Data block](#data-block) |
| `0x5001` | [Label block](#label-block) |

## Data Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier ("INFO") |
| 0x4 | 4 | Block size |
| 0x8 | | Data |

## Label Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier ("LABL") |
| 0x4 | 4 | Block size |
| 0x8 | 4 | Number of labels |
| 0xC | | [References] to [labels](#label) (0x5100) |

### Label
All labels are aligned to 4 bytes.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | [Reference] into [data block](#data-block) (0x1F00) |
| 0x8 | 4 | Name length without null terminator |
| 0xC | | Null-terminated label name |

[references]: Sound-File-Overview#section-reference
[reference]: Sound-File-Overview#section-reference
[Item id]: Sound-File-Overview#item-id
[Item ids]: Sound-File-Overview#item-id