[MK8](Home#mario-kart-8-wii-u) > Replay Files
---

Everything is encoded with big-endian byte order.

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | File header size (0x400) |
| 0x4 | 4 | Version number: `(major << 21) \| (minor << 11) \| patch` |
| 0x8 | 4 | Total file size |
| 0xC | 28 | [Creation date](#creation-date) |
| 0x28 | 4 | CRC32 hash of whole file |
| 0x2C | 488 | [Race info](#race-info)
| 0x214 | 28 | [Race kart info](#race-kart-info) |
| 0x230 | 256 | Unknown |
| 0x330 | 5 * 12 | Unknown |
| 0x36C | 2 | Unknown |
| 0x36E | 1 | Unknown |
| 0x36F | 1 | Padding |
| 0x370 | 2 | Unknown |
| 0x372 | 6 | Padding |
| 0x378 | 8 | [Race kart result](#race-kart-result) |
| 0x380 | 1 | Unknown |
| 0x381 | 127 | Unknown |
| 0x400 | | [Replay data](#replay-data) |

## Creation Date
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Year |
| 0x4 | 4 | Month |
| 0x8 | 4 | Day |
| 0xC | 4 | Weekday |
| 0x10 | 4 | Hour |
| 0x14 | 4 | Minute |
| 0x18 | 4 | Second |

## Race Info
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 12 * 28 | [Race kart info](#race-kart-info) (x12) |
| 0x150 | 152 | Unknown |

## Race Kart Info
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Unknown |
| 0x4 | 4 | Unknown |
| 0x8 | 4 | Unknown |
| 0xC | 4 | Unknown |
| 0x10 | 1 | Unknown |
| 0x11 | 1 | Unknown |
| 0x12 | 2 | Padding |
| 0x14 | 4 | Unknown |
| 0x18 | 4 | Unknown |

## Race Kart Result
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Unknown |
| 0x4 | 4 | Unknown |

## Replay Data
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | CRC32 hash of replay header |
| 0x4 | 4 | Replay header size |
| 0x54 | 4 | Replay data size |
| | | Yaz0 compressed replay frames |