Meta data: [NModelFormat::SMetaData](#nmodelformatsmetadata)

| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor (CMDL/SMDL/WMDL) |

## CMDL Form
| Type | Description |
| --- | --- |
| [Model Chunks](#model-chunks) | Model data |

## SMDL Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | SKHD chunk ([NModelFormat::SSkinnedModelHeader](#nmodelformatsskinnedmodelheader)) |
| [Model Chunks](#model-chunks) | Model data |

### NModelFormat::SSkinnedModelHeader
| Type | Description |
| --- | --- |
| Uint32 | Unknown |

## WMDL Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | WDHD chunk ([NModelFormat::SWorldModelHeader](#nmodelformatsworldmodelheader)) |
| [Model Chunks](#model-chunks) | Model data |

### NModelFormat::SWorldModelHeader
| Type | Description |
| --- | --- |
| Uint8 | Unknown |
| [RenderOctree](#renderoctree) | Render octree |
| [rstl::vector]&lt;[CAABox]&gt; | AA box list |
| [rstl::vector]&lt;float&gt; | Unknown |

### CRenderOctree
| Type | Description |
| --- | --- |
| [CFourCC] | Type |
| Uint32 | Unknown |
| Uint32 | field_0 |
| Uint32 | field_4 |
| Uint32 | field_8 |
| [CAABox] | field_C |
| [rstl::vector]&lt;Uint32&gt; | field_28 |
| [rstl::vector]&lt;Uint32&gt; | field_34 |
| [rstl::vector]&lt;Uint8&gt; | field_40 |
| [rstl::vector]&lt;[CAABox]&gt; | field_4C |

## Model Chunks
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | HEAD chunk |
| [CChunkDescriptor] | MTRL chunk |
| [CChunkDescriptor] | MESH chunk |
| [CChunkDescriptor] | VBUF chunk |
| [CChunkDescriptor] | IBUF chunk |
| [CChunkDescriptor] | GPU chunk |

## NModelFormat::SMetaData
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | field_4 |
| [rstl::vector]&lt;[NModelFormat::SReadBufferInfo](#nmodelformatsreadbufferinfo)&gt; | field_8 |
| [rstl::vector]&lt;[NModelFormat::SBufferInfo](#nmodelformatsbufferinfo)&gt; | field_14 |
| [rstl::vector]&lt;[NModelFormat::SBufferInfo](#nmodelformatsbufferinfo)&gt; | field_20 |

### NModelFormat::SReadBufferInfo
| Type | Description |
| --- | --- |
| Uint32 | Size |
| Uint32 | Offset |

### NModelFormat::SBufferInfo
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | field_0 |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAABox]: DKCTF-Types#caabox
[CFourCC]: DKCTF-Types#cfourcc
[rstl::vector]: DKCTF-Types#rstlvector