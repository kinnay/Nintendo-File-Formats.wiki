## [DKC:TF](Home#donkey-kong-country-tropical-freeze-wii-u) > Loose Data (LDTA)

| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

### CHAR Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [LDCH chunk](#ldch-chunk) |

### LDCH Chunk
The name 'loose data' suggests that this file may contain any kind of data. However, in DKC:TF this file is only used to store controller button mappings, and the LDCH chunk simply contains a [SLdrGameControls](DKCTF-Ldr-Types-(D-O)#sldrgamecontrols) struct.

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor