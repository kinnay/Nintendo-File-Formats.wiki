Meta data: [NMaterialFormat::SMetaData](#nmaterialformatsmetadata)

| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

The data in this form is zlib compressed.

| Type | Description |
| --- | --- |
| [CChunkDescriptor] | EXPT chunk ([NMaterialFormat::SMaterialIdentifier](#nmaterialformatsmaterialidentifier)) |
| [CFormDescriptor] | [MTRL form](#mtrl-form) |

## NMaterialFormat::SMaterialIdentifier
| Type | Description |
| --- | --- |
| [CFourCC] | Material type |
| [List]&lt;[NMaterialFormat::CMaterialPermutation](#nmaterialformatcmaterialpermutation)&gt; | Permutation list |

### NMaterialFormat::CMaterialPermutation
| Type | Description |
| --- | --- |
| Uint32 | Shader id |
| Uint32 | Permutation id |

## MTRL Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | SGX2 chunk |

### SGX2 Chunk
| Type | Description |
| --- | --- |
| Uint32 | Flags<br>`0x1`: toc present |
| Uint32 | Size of toc. *Only present if `flags & 1`.* |
| [NMaterialArchive::SMaterialArchiveTOC](#nmaterialarchivesmaterialarchivetoc) | Material archive toc. *Only present if `flags & 1`.* |
| [List]&lt;[CShaderPart](#cshaderpart)&gt; | Shader parts |
| [List]&lt;[NMaterialArchive::SMaterialImportDesc](#nmaterialarchivesmaterialimportdesc)&gt; | Material import descs |

### NMaterialArchive::SMaterialArchiveTOC
| Type | Description |
| --- | --- |
| [List]&lt;NMaterialArchive::SShaderSourceTOCEntry&gt; | Shader source toc entries |
| [List]&lt;NMaterialArchive::SMaterialTOCEntry&gt; | Material toc entries |

### CShaderPart
A shader part contains a Gfx2 shader. Shader parts are referenced by the [shader import descs](#nmaterialarchivesmaterialimportdesc).

| Type | Description |
| --- | --- |
| Bool | State |
| [CString] | Name |
| Uint32 | Data size |
| | Data |

### NMaterialArchive::SMaterialImportDesc
| Type | Description |
| --- | --- |
| [CFourCC] | Type |
| Uint16 | Unknown (always 1) |
| [List]&lt;[NMaterialArchive::SShaderImportDesc](#nmaterialarchivesshaderimportdesc)&gt; | Shader import descs |

### NMaterialArchive::SShaderImportDesc
| Type | Description |
| --- | --- |
| Uint64 | field_0 |
| Uint32 | Shader part index 1 |
| Uint32 | Shader part index 2 |
| Uint32 | Shader part index 3 |
| Uint32 | field_14 |
| [CShaderDefines](#cshaderdefines) | Shader defines |
| [List]&lt;Uint8&gt; | Uniform data |

#### CShaderDefines
| Type | Description |
| --- | --- |
| [List]&lt;[CString]&gt; | Strings |
| Uint32 | field_14 |

## NMaterialFormat::SMetaData
| Type | Description |
| --- | --- |
| Uint32 | Unknown (always 1) |
| Uint32 | Version (always 12) |
| Uint32 | Compressed data size |
| Uint32 | Decompressed data size |
| Uint32 | Offset to compressed data in material file |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[List]: DKCTF-Types#list
[CString]: DKCTF-Types#cstring