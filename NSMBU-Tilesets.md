NSMBU tilesets are SARC archives. Self-contained tileset files in the unit folder are Yaz0 compressed. The archive contains the following files (replace '%' by the name of the tileset):

| Filename | Description |
| --- | --- |
| BG_chk/d_bgchk_%.bin | Collision/behavior data |
| BG_tex/%.gtx | Texture |
| BG_tex/%_nml.gtx | Normal map |
| BG_unt/%.bin | Tile information |
| BG_unt/%_hd.bin | [Tile groups](#tile-group-file) |

## Tile Group File
This file contains an instance of the following struct for each tile object:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Offset into tile description file |
| 0x2 | 1 | Width |
| 0x3 | 1 | Height |
| 0x4 | 2 | Unknown |