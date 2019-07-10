## [GFD](Home#gfd) > Texture / Shader (Gfx2)

This file contains GX2 textures or shaders and usually has the filename extension 'gtx' or 'gsh'. The file starts with a [header](#file-header), which is followed by one or more [blocks](#block). A special [block type](#block-type) indicates the end of the file.

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`Gfx2`) |
| 0x4 | 4 | Header size (always 0x20) |
| 0x8 | 4 | Major version (should be 7) |
| 0xC | 4 | Minor version (should be 1) |
| 0x10 | 4 | GPU version (should be 2) |
| 0x14 | 4 | Align mode |
| 0x18 | 8 | Padding |

## Block
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`BLK{`) |
| 0x4 | 4 | Header size (always 0x20) |
| 0x8 | 4 | Major version (should be 1) |
| 0xC | 4 | Minor version (should be 0) |
| 0x10 | 4 | Block type |
| 0x14 | 4 | Data size |
| 0x18 | 8 | Padding |
| 0x20 | | Data |

### Block Types
| Value | Type | Content |
| --- | --- | --- |
| 1 | End of file | Nothing |
| 3 | Vertex shader header | GX2VertexShader struct and more |
| 5 | Vertex shader program | Raw shader binary |
| 6 | Pixel shader header | GX2PixelShader struct and more |
| 7 | Pixel shader program | Raw shader binary |
| 8 | Geometry shader header | GX2GeometryShader struct and more |
| 9 | Geometry shader program | Raw shader binary |
| 10 | Geometry shader copy program | Raw shader binary |
| 11 | Texture header | GX2Surface struct |
| 12 | Texture image | Raw texture data |
| 13 | Texture mipmaps | Raw texture data (mipmaps) |

### Relocation
Because it's impossible to store raw pointers in a file, the pointers in the GX2 structures are given special treatment. The shader binaries and texture data are stored in a separate block. These blocks must immediately follow the block with the structure that they belong to. The GX2Surface structs don't have any other pointers, but the shader structs have various pointer fields (e.g. a pointer to a list of GX2UniformVar structs). These are stored in the gsh file in a weirdly complicated way.

The shader header block ends with a struct containing relocation info:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`}BLK`) |
| 0x4 | 4 | Size (always 0x28) |
| 0x8 | 4 | Always 0 |
| 0xC | 4 | Size of shader data (structures and string table) |
| 0x10 | 4 | Offset to shader data (normally 0) |
| 0x14 | 4 | Size of string table |
| 0x18 | 4 | Offset to string table (normally right behind the structs in the shader data) |
| 0x1C | 4 | Always 0 |
| 0x20 | 4 | Number of relocations |
| 0x24 | 4 | Offset to relocation table (normally right behind the shader data) |

All offsets are stored as 0xAAABBBBB, where AAA is a tag indicating the type of the offset and BBBBB is the actual offset (relative to the start of the shader header block data).

| Tag | Description |
| --- | --- |
| 0xCA7 | This offset points to a string in the string table |
| 0xD06 | This offset points to other data |

The pointers in the shader structures are stored as offsets with tag as well. After the block has been loaded into memory, these offsets are turned into real pointers. The relocation table tells the loader which fields are offsets that need fixing. It contains a list of offsets (with tag) that point to the offsets that should be relocated.