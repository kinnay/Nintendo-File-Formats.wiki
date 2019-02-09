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
| Uint8 | Filter mode |
| Uint8 | Texture wrap 1 |
| Uint8 | Texture wrap 2 |
| Uint8 | Texture wrap 3 |

## NTextureFormat::SMetaData
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | Alloc category |
| Uint32 | Filesize without GPU chunk |
| Uint32 | field_C |
| Uint32 | Compressed data offset |
| Uint32 | Compressed data size |
| [rstl::vector]&lt;[NTextureFormat::SCompressedBufferInfo](#ntextureformatscompressedbufferinfo)&gt; | Buffer info |

### NTextureFormat::SCompressedBufferInfo
| Type | Description |
| --- | --- |
| Uint32 | Decompressed size |
| Uint32 | Compressed size |
| Uint32 | Offset |

[rstl::vector]: DKCTF-Types#rstlvector
[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor