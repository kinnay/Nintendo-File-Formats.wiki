| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

## ROOM Form
| Type | Description |
| --- | --- |
| [CFormDescriptor] | [Room header (ROOM)](#room-header-form) |
| [CFormDescriptor]<br>[CFormDescriptor]<br>...<br>[CFormDescriptor] | [Script layers (LAYR)](#cscriptlayer) |

## Room Header Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [RMHD chunk (header)](#rmhd-chunk) |
| [CChunkDescriptor] | [PGRP chunk (performance groups)](#pgrp-chunk) |
| [CChunkDescriptor] | [LGEN chunk (generated objects)](#lgen-chunk) |
| [CFormDescriptor]<br>[CFormDescriptor]<br>...<br>[CFormDescriptor] | [Load unit forms (LUNT)](#lunt-form) |

### RMHD Chunk
| Type | Description |
| --- | --- |
| Uint16 | Unknown |

### PRGP Chunk
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;[CScriptPerformanceGroup](#cscriptperformancegroup)&gt; | Performance groups. The number of entries is stored as Uint16 instead of Uint32. |

#### CScriptPerformanceGroup
| Type | Description |
| --- | --- |
| Uint32 | Name length |
| Char[] | Name |
| [CGuid] | Editor id |
| Bool | Is active |
| [rstl::vector]&lt;[CGuid]&gt; | Referenced layers. The number of entries is stored as Uint16 instead of Uint32. |

### LGEN Chunk
| Type | Description |
| --- | --- |
| [rstl::map]&lt;[CGuid], [CGuid]&gt; | Object map |

### LUNT Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [LUHD chunk (header)](#luhd-chunk) |
| [CChunkDescriptor] | [LRES chunk (resource ids)](#lres-chunk) |
| [CChunkDescriptor] | [LLYR chunk (layer ids)](#llyr-chunk) |

#### LUHD Chunk
| Type | Description |
| --- | --- |
| Uint32 | Name length |
| Char[] | Load unit name |
| [CGuid] | Load unit id |
| Uint16 | Flags |

#### LRES Chunk
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;[CObjectId]&gt; | Resource ids |

#### LLYR Chunk
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;[CGuid]&gt; | Layer ids |

## CScriptLayer
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [LHED chunk (header)](#lhed-chunk) |
| [CFormDescriptor] | [GSRP form (generated objects)](#gsrp-form) |
| [CFormDescriptor] | [SRIP form (script components)](#srip-form) |

### LHED Chunk
| Type | Description |
| --- | --- |
| Uint32 | Name length |
| Char[] | Script layer name |
| [CGuid] | Layer id |
| Uint16 | Unknown |
| [rstl::vector]&lt;[CGuid]&gt; | Load unit ids. The number of entries is stored as Uint16 instead of Uint32. |
| [CGuid] | Unknown |
| Bool | Unknown |

### GSRP Form
These components can be spawned by a GeneratorGOC. This form is filled with GGOB chunks containing the following data:

| Type | Description |
| --- | --- |
| [CGuid] | Object id |
| [rstl::vector]&lt;[CGameObjectComponent](#cgameobjectcomponent)&gt; | Components. The number of entries is stored as Uint16 instead of Uint32. |

### SRIP Form
This form is filled with [CGameObjectComponent](#cgameobjectcomponent) chunks.

### CGameObjectComponent 
A CGameObjectComponent is stored as a COMP chunk with the following content:

| Type | Description |
| --- | --- |
| Uint32 | [Component type hash](DKCTF-Script-Components) |
| [CGuid] | Component id |
| Uint32 | Name length |
| Char[] | Component name |
| [rstl::vector]&lt;[SConnection](#sconnection)&gt; | Connections. The number of entries is stored as Uint16 instead of Uint32. |
| [rstl::vector]&lt;[SScriptLink](#sscriptlink)&gt; | Script links. The number of entries is stored as Uint16 instead of Uint32. |
| ... | [Component data](DKCTF-Script-Components) |

#### SConnection
| Type | Description |
| --- | --- |
| [CFourCC] | Connection id 1 |
| [CFourCC] | Connection id 2 |
| [CGuid] | Component id |
| Uint16 | Unknown |
| Uint8 | Unknown |
| Uint8 | Unknown |

#### SScriptLink
| Type | Description |
| --- | --- |
| [CFourCC] | Link id |
| [CGuid] | Component id |
| Uint8 | Unknown |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap