## [LMS](Home#lms) > File Format Overview

This page describes the general structure of files loaded by the LMS library. The files start with a [header](#file-header) which is followed by different kinds of [blocks](#block-header). All blocks are aligned to 16 bytes. The space between two blocks is padded with 0xAB bytes.

## File Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 8 | Magic number |
| 0x8 | 2 | Endianness (0xFEFF=Big, 0xFFFE=Little) |
| 0xA | 2 | Unknown (always 0?) |
| 0xC | 1 | Message encoding (0=UTF-8, 1=UTF-16, 2=UTF-32) |
| 0xD | 1 | Unknown (always 3?) |
| 0xE | 2 | Number of blocks |
| 0x10 | 2 | Unknown (always 0?) |
| 0x12 | 4 | Filesize |
| 0x16 | 10 | Padding |

## Block Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Block type |
| 0x4 | 4 | Block size (without header) |
| 0x8 | 8 | Padding |
| 0x10 | | Block data |