## [NintendoWare](Home#nintendoware) > Layout Image (FLIM)

BFLIM files start with the texture data. A footer is stored behind the texture data. This probably makes it easier to align the texture data in memory. The footer is found by examining the last 4 bytes of the file, which contain the size of the texture data.

## Footer
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number (`FLIM`) |
| 0x4 | 2 | Endianness (0xFEFF=Big, 0xFFFE=Little) |
| 0x6 | 2 | Footer size (0x14) |
| 0x8 | 4 | [Version number](#known-versions) |
| 0xC | 4 | Filesize |
| 0x10 | 2 | Number of sections |
| 0x12 | 2 | Padding |
| 0x14 | | Sections. All sections are aligned to 4 bytes. |
| | 4 | Size of texture data |

### Known Versions
| Version | Description |
| --- | --- |
| `2.2.0.0` | Oldest known version. |
| `3.3.0.0` | Some image formats were added. |

## Image Section
Contains information about the image.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Identifier (`imag`) |
| 0x4 | 4 | Section size (0x10) |
| 0x8 | 2 | Width |
| 0xA | 2 | Height |
| 0xC | 2 | Alignment |
| 0xE | 1 | Format |
| 0xF | 1 | `value & 31`: Tile mode<br>`value >> 5`: Swizzle |