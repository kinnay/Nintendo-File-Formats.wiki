## [NintendoWare](Home#nintendoware) > Particle File

This file contains resources for particle effects.

The file is structured as follows:

* [File header](#file-header)
* Unknown
* Texture section
* [String table](#string-table)
* [Shader section](#shader-section)
* `KEYA` section
* VBuf section
* Unknown section

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`EFTF`) |
| 0x4 | 4 | Version number |
| 0x8 | 4 | Number of effects |
| 0xC | 4 | Unknown |
| 0x10 | 4 | Offset to string table |
| 0x14 | 4 | Texture section offset |
| 0x18 | 4 | Texture section size |
| 0x1C | 4 | Shader section offset |
| 0x20 | 4 | Shader section size |
| 0x24 | 4 | `KEYA` section offset |
| 0x28 | 4 | `KEYA` section size |
| 0x2C | 4 | Vbuf section offset |
| 0x30 | 4 | Vbuf section size |
| 0x34 | 4 | Unknown offset |
| 0x38 | 4 | Unknown size |
| 0x3C | 4 | Unknown |

## String Table
The string table simply contains a bunch of null-terminated strings. The first string in the string table is the name of the particle set.

## Shader Section
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Number of shaders |
| 0x4 | 4 | Shader section size |
| 0x8 | 4 | Unknown |
| 0xC | 4 | Unknown |
| 0x10 | 4 | Offset to gsh files |
| 0x14 | 4 | Offset to [shader info](#shader-info) list |

### Shader Info
One per shader.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 0x78 | Unknown |