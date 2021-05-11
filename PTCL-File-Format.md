## [NintendoWare](Home#nintendoware) > Particle File

This file contains resources for particle effects. In newer versions of the file format (`EFTF`) the first string in the string table is the name of the particle set.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`SPBD` or `EFTF`) |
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