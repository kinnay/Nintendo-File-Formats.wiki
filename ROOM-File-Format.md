| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

## ROOM Form
| Type | Description |
| --- | --- |
| [CFormDescriptor] | [Room header (ROOM)](#room-header-form) |
| [CFormDescriptor]<br>[CFormDescriptor]<br>...<br>[CFormDescriptor] | Script layers (LAYR) |

## Room Header Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [RMHD chunk (header)](#rmhd-chunk) |
| [CChunkDescriptor] | [PGRP chunk (performance groups)](#pgrp-chunk) |
| [CChunkDescriptor] | [LGEN chunk (generated objects)](#lgen-chunk) |
| [CFormDescriptor]<br>[CFormDescriptor]<br>...<br>[CFormDescriptor] | Load unit forms (LUNT) |

### RMHD Chunk
| Type | Description |
| --- | --- |
| Uint16 | Unknown |

### PRGP Chunk
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;CScriptPerformanceGroup&gt; | Performance groups. The number of entries is stored as Uint16 instead of Uint32. |

### LGEN Chunk
| Type | Description |
| --- | --- |
| [rstl::map]&lt;[CGuid], [CGuid]&gt; | Object map |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[CGuid]: DKCTF-Types#cguid
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap