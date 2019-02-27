| Table of Contents | |
| --- | --- |
| [CFourCC](#cfourcc)                   | [CVector3f](#cvector3f) |
| [CGuid](#cguid)                       | [CVector4i](#cvector4i) |
| [CObjectId](#cobjectid)               | [CColor4f](#ccolor4f) |
| [CObjectTag](#cobjecttag)             | [CAABox](#caabox) |
| [CAssetHeader](#cassetheader)         | [rstl::string](#rstlstring) |
| [CFormDescriptor](#cformdescriptor)   | [rstl::vector](#rstlvector) |
| [CChunkDescriptor](#cchunkdescriptor) | [rstl::map](#rstlmap) |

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

## CAssetHeader
| Type | Description |
| --- | --- |
| Uint16 | Type id |
| Uint16 | Version |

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
| Uint32 | Unknown |
| Uint64 | Data offset |

## CVector3f
| Type | Description |
| --- | --- |
| Float | x |
| Float | y |
| Float | z |

## CVector4i
| Type | Description |
| --- | --- |
| Int32 | x |
| Int32 | y |
| Int32 | z |
| Int32 | w |

## CColor4f
| Type | Description |
| --- | --- |
| Float | red |
| Float | green |
| Float | blue |
| Float | alpha |

## CAABox
| Type | Description |
| --- | --- |
| [CVector3f](#cvector3f) | Low edge |
| [CVector3f](#cvector3f) | High edge |

## rstl::string
| Type | Description |
| --- | --- |
| Char[] | Null-terminated string |

## rstl::vector
| Type | Description |
| --- | --- |
| Uint32 | Number of entries |
| | Entries |

## rstl::map
| Type | Description |
| --- | --- |
| Uint16 | Number of key-value pairs |
| | First key |
| | First value |
| | ... |
| | Last key |
| | Last value |