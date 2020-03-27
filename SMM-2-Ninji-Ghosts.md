## [SMM 2](Home#super-mario-maker-2) > Ninji Ghosts

Ninji ghosts are downloaded from the [server](https://github.com/Kinnay/NintendoClients/wiki) with the [GetEventCourseGhost](https://github.com/Kinnay/NintendoClients/wiki/Data-Store-Protocol-(SMM-2)) method. Ninji ghosts are zlib compressed and may use up to 0x8000 bytes.

A decompressed ghost always uses exactly 0x24A36 bytes:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 0x3C | [File header](#file-header) |
| 0x3C | 0x249FA | Unknown |

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Unknown |
| 0x4 | 4 | Unknown |
| 0x8 | 4 | Unknown |
| 0xC | 4 | Unknown |
| 0x10 | 4 | Unknown |
| 0x14 | 1 | Unknown |
| 0x15 | 1 | Unknown |
| 0x16 | 2 | Unknown |
| 0x18 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x18 | 4 | Unknown |
| 0x18 | 4 | Unknown |