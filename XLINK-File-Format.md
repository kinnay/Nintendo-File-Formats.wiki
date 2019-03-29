This format is used by .bslnk and .belnk files (sound links and effect links).

The header is structured as follows:

| Offset | Size | Description |
| --- | --- | --- |
| 0x0 | 4 | magic (`XLNK`) |
| 0x4 | 4 | dataSize |
| 0x8 | 4 | version |
| 0xC | 4 | numResParam |
| 0x10 | 4 | numResAssetParam |
| 0x14 | 4 | numResTriggerOverwriteParam |
| 0x18 | 4 | triggerOverwriteParamTablePos |
| 0x1C | 4 | localPropertyNameRefTablePos |
| 0x20 | 4 | numLocalPropertyNameRefTable |
| 0x24 | 4 | numLocalPropertyEnumNameRefTable |
| 0x28 | 4 | numDirectValueTable |
| 0x2C | 4 | numRandomTable |
| 0x30 | 4 | numCurveTable |
| 0x34 | 4 | numCurvePointTable |
| 0x38 | 4 | ? |
| 0x3C | 4 | numUser |
| 0x40 | 4 | conditionTablePos |
| 0x44 | 4 | nameTablePos |

The rest of the file format has not yet been investigated.