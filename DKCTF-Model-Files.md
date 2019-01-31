| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

## CMDL Form
| Type | Description |
| --- | --- |
| [Model Chunks](#model-chunks) | Model data |

## SMDL Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | SKHD chunk ([NModelFormat::SSkinnedModelHeader](#nmodelformatsskinnedmodelheader)) |
| [Model Chunks](#model-chunks) | Model data |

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
| [rstl::vector]&lt;[CAABox]&gt; | AABox list |
| [rstl::vector]&lt;float&gt; | Unknown |

## Model Chunks


[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAABox]: DKCTF-Types#caabox
[rstl::vector]: DKCTF-Types#rstlvector