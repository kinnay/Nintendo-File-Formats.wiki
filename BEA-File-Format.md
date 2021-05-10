## [NintendoWare](Home#nintendoware) > [Bezel](Bezel-File-Format) > Bezel Archive (BEA)

This is an archive format used by the Bezel engine.

The subfiles are stored compressed behind the relocation table. The filesize in the file header also does not include the compressed subfiles.

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 32 | [Bezel header](Bezel-File-Format#file-header) (`SCNE`) |
| 0x20 | 2 | Number of subfiles |
| 0x22 | 2 | Unknown |
| 0x24 | 4 | Unknown |
| 0x28 | 8 | Address of file info pointers |
| 0x30 | 8 | Address of dictionary section |
| 0x38 | 8 | Unknown |
| 0x40 | 8 | Address of archive name |
| 0x48 | | File info pointers |
| | | 40 unknown bytes per subfile (all 0?) |
| | | [Dictionary section](#dictionary-section) |

### File Info Pointer
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | Address of [ASST block](#asst-block) |

## ASST Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 16 | [Block header](#block-header) (`ASST`) |
| 0x10 | 1 | Unknown |
| 0x11 | 1 | Unknown |
| 0x12 | 2 | Unknown |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x1C | 20 | Unknown |

## Dictionary Section
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Signature (`_DIC`) |
| 0x4 | | Unknown |