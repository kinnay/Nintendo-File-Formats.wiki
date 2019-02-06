NSMBU tilesets are SARC archives. Self-contained tileset files in the unit folder are Yaz0 compressed. The archive contains the following files (replace '%' by the name of the tileset):

| Filename | Description |
| --- | --- |
| BG_chk/d_bgchk_%.bin | [Collision behavior data](#tile-collision-file) |
| BG_tex/%.gtx | Texture |
| BG_tex/%_nml.gtx | Normal map |
| BG_unt/%.bin | [Tile object layout](#tile-object-layout) |
| BG_unt/%_hd.bin | [Tile objects](#tile-object-file) |

Pa0 tileset files also contain the following animation textures:

| Filename |
| --- |
| belt_conveyor_anime.gtx |
| block_anime.gtx |
| block_anime_L.gtx |
| hatena_anime.gtx |
| hatena_anime_L.gtx |
| tuka_coin_anime.gtx |

## Tile Collision File
This file describes the collision behavior of the tile. It contains one instance of the following struct for every tile:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | `.......A..BBCCCC` |

| Field | Description |
| --- | --- |
| A | Terrain type |
| B | [Collision parameter](#collision-parameters) |
| C | [Collision type](#collision-type) |
| `.` | Unknown or padding |

### Collision Type
| Value | Description |
| --- | --- |
| 1 | Rails |
| 14 | Climbable rock wall |

### Collision Parameters
#### Rails
| Value | Description |
| --- | --- |
| 4 | Horizontal |
| 5 | Vertical |

## Tile Object Layout File
This file describes which tiles belong to a tile object and its repetition patterns.

## Tile Object File
This file contains an instance of the following struct for each tile object:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Offset into [tile object layout file](#tile-object-layout-file) |
| 0x2 | 1 | Width |
| 0x3 | 1 | Height |
| 0x4 | 2 | Randomization: 0xXY |

### Randomization
| X | Description |
| --- | --- |
| 0 | No restrictions |
| 1 | Tile may not be the same as left or right neighbour |
| 2 | Tile may not be the same as upper or lower neighbour |
| 3 | Tile may not be the same as any neighbour tile |

Y specifies the number of tiles that are chosen from randomly.