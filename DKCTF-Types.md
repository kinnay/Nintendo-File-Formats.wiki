| Table of Contents |
| --- |
| [CFourCC](#cfourcc) |
| [CGuid](#cguid) |
| [CObjectId](#cobjectid) |
| [CObjectTag](#cobjecttag) |
| [CFormDescriptor](#cformdescriptor) |
| [CChunkDescriptor](#cchunkdescriptor) |
| [CVector3f](#cvector3f) |
| [CAABox](#caabox) |
| [rstl::vector](#rstlvector) |
| [rstl::string](#rstlstring) |

## CFourCC
| Type | Description |
| --- | --- |
| Char[4] | Identifier |

## CGuid
| Type | Description |
| --- | --- |
| Uint32 | Part 1 |
| Uint16 | Part 2 |
| Uint16 | Part 3 |
| Uint64 | Part 4 |

## CObjectId
| Type | Description |
| --- | --- |
| [CGuid](#cguid) | Guid |

## CObjectTag
| Type | Description |
| --- | --- |
| Char[4] | Type |
| [CGuid](#cguid) | Object id |

## CFormDescriptor
| Type | Description |
| --- | --- |
| [CFourCC](#cfourcc) | Identifier ("RFRM") |
| Uint64 | Data size |
| Uint64 | Unknown |
| [CFourCC](#cfourcc) | Form type |
| Uint32 | Version number |
| Uint32 | Version number |
| ... | Form data |

## CChunkDescriptor
| Type | Description |
| --- | --- |
| [CFourCC](#cfourcc) | Chunk type |
| Uint64 | Data size |
| Uint64 | Unknown |
| Uint64 | Data offset |

## CVector3f
| Type | Description |
| --- | --- |
| float | x |
| float | y |
| float | z |

## CAABox
| Type | Description |
| --- | --- |
| [CVector3f](#cvector3f) | field_0 |
| [CVector3f](#cvector3f) | field_C |

## rstl::vector
| Type | Description |
| --- | --- |
| Uint32 | Number of entries |
| | Entries |

## rstl::string
| Type | Description |
| --- | --- |
| Char[] | Null-terminated string |