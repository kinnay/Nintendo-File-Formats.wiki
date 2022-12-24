[SNES Online](https://github.com/kinnay/Nintendo-File-Formats/wiki#snes---nintendo-switch-online) > SFROM Files
---

An SFROM file contains the code and data of an emulated SNES game. It has the following structure:

* Unknown
* [Configuration info](#configuration-info)
* [Footer](#footer)

## Configuration Info
This section contains an array of configuration chunks. Every configuration chunk starts with a single character that indicates its type, which is followed by the configuration value.

If the character is lowercase, the value contains exactly one byte:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Chunk type (`a-z`) |
| 0x1 | 1 | Value |

If it is uppercase, the next three bytes specify the size of the value:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Chunk type (`A-Z`) |
| 0x1 | 3 | Value size (N) |
| 0x4 | N | Value |

The following configuration types are valid:

| Type | Description |
| --- | --- |
| `A` | Unknown |
| `D` | Unknown |
| `G` | Game id |
| `P` | Unknown |
| `S` | Unknown |
| `U` | Unknown |
| `a` | Unknown |
| `c` | Unknown |
| `e` | Unknown |
| `h` | Unknown |
| `j` | Unknown |
| `m` | Unknown |
| `p` | Unknown |
| `r` | Unknown |
| `t` | Unknown |
| `v` | Audio volume |

## Footer

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Configuration info size |
| 0x4 | 4 | Magic number (`Can1`) |