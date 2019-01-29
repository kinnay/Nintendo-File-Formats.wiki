| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 0x10 | [Header](#header) |
| 0x10 | 0x204 * 6 | [Main slots](#save-slot) (3 for NSMBU, 3 for NSLU) |
| 0xC28 | 0x204 * 6 | [Quick save slots](#save-slot) (3 for NSMBU, 3 for NSLU) |
| 0x1840 | 0x360C | [Challenge data](#challenge-data) |
| 0x4E4C | 0xA8 | [Boost rush data](#boost-rush-data) |
| 0x4EF4 | 0x5F38 | [Coin edit data](#coin-edit-data) |
| 0xAE2C | 0x94 | [Telemetry stats](#telemetry-stats) |
| 0xAEC0 | 0x274 | [Mii data](#mii-data) |

## Header
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Magic number ("RPSD") |
| 0x4 | 1 | Version (always 1) |
| 0x5 | 1 | Version (always 0) |
| 0x6 | 1 | Version (always 2) |
| 0x7 | 1 | Last used slot index |
| 0x8 | 1 | Bool indicating if the game has notified you about NSLU |
| 0x9 | 1 | Button layout |
| 0xA | 2 | Padding |
| 0xC | 4 | CRC32 |

## Save Slot
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | Bool indicating if this is a valid (used) save slot |
| 0x1 | 1 | Last number of players |
| 0x2 | 1 | Number of coins |
| 0x3 | 1 | Rock-candy mine switch state |
| 0x4 | 3 | [World map location](#world-map-location) |
| 0x7 | 3 | [World map location](#world-map-location) |
| 0xA | 1 | Unknown |
| 0xB | 1 | Unknown |
| 0xC | 1 * 4 | Lives of each player |
| 0x10 | 1 * 4 | Character of each player |
| 0x14 | 1 * 4 | Powerup of each player |
| 0x18 | 1 * 4 | Game overs of each player |
| 0x1C | 2 | Finished worlds flags |
| 0x1E | 1 | Game completion flags:<br>0x02: All levels beaten<br>0x08: All star coins collected<br>0x10: All exits reached |
| 0x1F | 1 | Unknown |
| 0x20 | 12 | Unknown (Vector3f) |
| 0x2C | 1 | Unknown |
| 0x2D | 1 | Unknown |
| 0x2E | 1 | Unknown |
| 0x2F | 1 | Unknown |
| 0x30 | 4 | Score |
| 0x34 | 16 | Unknown |
| 0x44 | 2 | Credits highscore (coins) |
| 0x46 | 3 | Airship location ([world map location](#world-map-location) | 0x49 | 1 | Nabbit world number |
| 0x4A | 1 | Nabbit world number |
| 0x4B | 1 | Unknown |
| 0x4C | 1 | Unknown |
| 0x4D | 1 | Unknown |
| 0x4E | 1 | Unknown |
| 0x4F | 1 | Unknown |
| 0x50 | 1 | Unknown |
| 0x51 | 1 | Unknown |
| 0x52 | 1 | Unknown |
| 0x53 | 1 | Unknown |
| 0x54 | 1 | Unknown |
| 0x55 | 1 | Available baby yoshi flags |
| 0x56 | 1 | Active baby yoshi |
| 0x57 | 1 | Unknown |
| 0x58 | 1 | Unknown |
| 0x59 | 1 | Unknown |
| 0x5A | 1 | Reappear counter for balloon yoshi |
| 0x5B | 1 | Reappear counter for bubble yoshi |
| 0x5C | 1 * 4 | Unknown |
| 0x60 | 1 * 4 | Ambush items |
| 0x64 | 1 * 7 | Nabbit related |
| 0x6B | 1 * 123 | Level completion flags:<br>0x1: Unlocked<br>0x2: Played
| 0xE6 | 1 * 62 | Death counter for each level |
| 0x124 | 1 * 41 | Star coins for each level |
| 0x14D | 1 * 10 | Inventory items |
| 0x157 | 0x6D | [Ambush data](#ambush-data) |
| 0x1C4 | 0x38 | [Secret island statistics](#secret-island-statistics) |

### World map location
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 1 | World number |
| 0x1 | 1 | Section id |
| 0x2 | 1 | Node id |

### Ambush Data
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 5 * 2 | [World 1 enemies](#ambush-enemy) |
| 0xA | 5 * 3 | [World 2 enemies](#ambush-enemy) |
| 0x19 | 5 * 2 | [World 3 enemies](#ambush-enemy) |
| 0x23 | 5 * 5 | [World 4 enemies](#ambush-enemy) |
| 0x3C | 5 * 3 | [World 5 enemies](#ambush-enemy) |
| 0x4B | 5 * 3 | [World 7 enemies](#ambush-enemy) |
| 0x5A | 18 | Unknown |
| 0x6C | 1 | Unknown |

### Ambush Enemy
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 3 | [World map location](#world-map-location) |
| 0x3 | 1 | Unknown |
| 0x4 | 1 | Unknown |

### Secret Island Statistics
| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | Coins collected |
| 0x4 | 4 | Star coins collected |
| 0x8 | 4 | Goals reached |
| 0xC | 4 | Times applauded |
| 0x10 | 4 | Boost block distance |
| 0x14 | 4 | Mini boost block distance |
| 0x18 | 4 | Nabbits caught |
| 0x1C | 4 | Goombas stomped |
| 0x20 | 4 | Items collected |
| 0x24 | 4 | Goals reached with yoshi |
| 0x28 | 4 | Goals reached with baby yoshi |
| 0x2C | 4 | 1-Ups earned at goal |
| 0x30 | 4 | Fireworks at goal |
| 0x34 | 4 | 3-Up moons collected |