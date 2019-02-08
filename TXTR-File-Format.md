Meta data: [NTextureFormat::SMetaData](#ntextureformatsmetadata)

| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

## TXTR Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | HEAD chunk ([NTextureFormat::STextureHeader](#ntextureformatstextureheader)) |
| [CChunkDescriptor] | GPU chunk. This chunk contains the texture buffers |

### NTextureFormat::STextureHeader
| Type | Description |
| --- | --- |
| Uint32 | Type |
| Uint32 | Format |
| Uint32 | Width |
| Uint32 | Height |
| Uint32 | Depth |
| Uint32 | Tile mode |
| Uint32 | Swizzle |
| [rstl::vector]&lt;Uint32&gt; | Mipmap offsets |
| Uint32 | field_28 |
| Uint8 | field_2C |
| Uint8 | field_30 |
| Uint8 | field_34 |
| Uint8 | field_38 |

## NTextureFormat::SMetaData
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | Alloc category |
| Uint32 | Uncompressed size |
| Uint32 | field_C |
| Uint32 | Compressed data offset |
| Uint32 | Compressed data size |
| [rstl::vector]&lt;[NTextureFormat::SCompressedBufferInfo](#ntextureformatscompressedbufferinfo)&gt; | Buffer info |

### NTextureFormat::SCompressedBufferInfo
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | field_4 |
| Uint32 | field_8 |

[rstl::vector]: DKCTF-Types#rstlvector
[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor