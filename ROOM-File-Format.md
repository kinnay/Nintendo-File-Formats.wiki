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
| [CChunkDescriptor] | RMHD chunk (header) |
| [CChunkDescriptor] | PGRP chunk (performance groups) |
| [CChunkDescriptor] | LGEN chunk (generated objects) |
| [CFormDescriptor]<br>[CFormDescriptor]<br>...<br>[CFormDescriptor] | Load unit forms (LUNT) |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring