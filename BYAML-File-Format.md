## [AL](Home#al) / [LP](#lp) > Binary YAML

These files are similar to regular YAML files, but are encoded in binary form. They usually have the file extension `.byml`.

This page describes version 1 of the file format.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 2 | Magic number / BOM (`BY`: big endian, `YB`: little endian)
| 0x2 | 2 | Version number |
| 0x4 | 4 | Offset to string table 1 |
| 0x8 | 4 | Offset to string table 2 |
| 0xC | 4 | Unknown |
| 0x10 | 4 | Unknown |