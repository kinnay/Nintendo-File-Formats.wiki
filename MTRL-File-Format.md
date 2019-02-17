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
| [rstl::vector]&lt;[NMaterialFormat::SMaterialPermutation](#nmaterialformatsmaterialpermutation)&gt; | Permutation list |

### NMaterialFormat::SMaterialPermutation
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | field_4 |

## MTRL Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | SGX2 chunk |

### SGX2 Chunk
| Type | Description |
| --- | --- |
| Uint32 | Flags<br>`0x1`: toc present |
| Uint32 | Unknown. *Only present if `flags & 1`.* |
| [rstl::vector]&lt;NMaterialArchive::SShaderSourceTOCEntry&gt; | Shader source toc. *Only present if `flags & 1`.* |
| [rstl::vector]&lt;NMaterialArchive::SMaterialTOCEntry&gt; | Material toc. *Only present if `flags & 1`.* |
| [rstl::vector]&lt;[CShaderPart](#cshaderpart)&gt; | Shader parts |
| [rstl::vector]&lt;[NMaterialArchive::SMaterialImportDesc](#nmaterialarchivesmaterialimportdesc)&gt; | Material import descs |

### CShaderPart
| Type | Description |
| --- | --- |
| Bool | State |
| [rstl::string] | Name |
| Uint32 | Data size |
| | Data |

### NMaterialArchive::SMaterialImportDesc
| Type | Description |
| --- | --- |
| [CFourCC] | Type |
| Uint16 | field_4 |
| [rstl::vector]&lt;NMaterialArchive::SShaderImportDesc&gt; | Shader import descs |

### NMaterialArchive::SShaderImportDesc
| Type | Description |
| --- | --- |
| Uint64 | field_0 |
| Uint32 | Shader part index 1 |
| Uint32 | Shader part index 2 |
| Uint32 | Shader part index 3 |
| Uint32 | field_14 |
| [CShaderDefines](#cshaderdefines) | Shader defines |
| [rstl::vector]&lt;Uint8&gt; | Uniform data |

#### CShaderDefines
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;[rstl::string]&gt; | Strings |
| Uint32 | field_14 |

## NMaterialFormat::SMetaData
| Type | Description |
| --- | --- |
| Uint32 | field_0 |
| Uint32 | Version |
| Uint32 | Data size |
| Uint32 | field_C |
| Uint32 | Data offset |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring