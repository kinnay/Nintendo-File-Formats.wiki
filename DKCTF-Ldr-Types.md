These types are stored in the following way:

| Type | Description |
| --- | --- |
| Uint16 | Number of fields |
| ... | Fields |

Every field is stored as follows:

| Type | Description |
| --- | --- |
| Uint32 | Name hash |
| Uint16 | Data size |
| ... | Data |

The code that parses these structs was probably automatically generated from a C++ header or something similar. Unfortunately, only the CRC32 hash of each field name is stored in the file, and there's no real way to infer the name of a field from its hash. Not all fields of a struct must be stored in the file: if a field is not present a default value is used.

## SLdrModelLightingData
| Field | Type | Description |
| --- | --- | --- |
| `A07D9FDB` | Bool | field_0 |
| `60372DAE` | Bool | field_1 |
| `D3B7E396` | Bool | field_2 |
| `1AC9C6F6` | [CColor4f] | field_4 |
| `662B60D1` | Uint32 | field_14 |
| `6BB9C38C` | Uint32 | field_18 |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAssetHeader]: DKCTF-Types#cassetheader
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[CAABox]: DKCTF-Types#caabox
[CVector3f]: DKCTF-Types#cvector3f
[CColor4f]: DKCTF-Types#ccolor4f
[Property]: #property-format
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap