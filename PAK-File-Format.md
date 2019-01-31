| Type | Description |
| --- | --- |
| [CFormDescriptor] | [PACK form](#pack-form) |

## PACK Form
| Type | Description |
| --- | --- |
| [CFormDescriptor] | [TOCC form](#tocc-form) (table of contents) |

## TOCC Form
| Type | Description |
| --- | --- |
| [CChunkDescriptor] | [ADIR chunk](#adir-chunk) (asset directory) |
| [CChunkDescriptor] | [META chunk](#meta-chunk) (meta files) |
| [CChunkDescriptor] | [STRG chunk](#strg-chunk) (filenames) |

### ADIR Chunk
| Type | Description |
| --- | --- |
| Uint32 | Number of entries |
| [CPakFile::SAssetDirectoryEntry](#cpakfilesassetdirectoryentry) | Entries |
| ... | ... |

#### CPakFile::SAssetDirectoryEntry
| Type | Description |
| --- | --- |
| [CFourCC] | File type |
| [CObjectId] | File id |
| Uint64 | File offset |
| Uint64 | File size |

### META Chunk
Some file types have a metadata file. These are stored in this chunk with the same file id as their main file.

| Type | Description |
| --- | --- |
| Uint32 | Number of entries |
| [CPakFile::SMetaDataOffsetEntry](#cpakfilesmetadataoffsetentry) | Entries |
| ... | ... |

#### CPakFile::SMetaDataOffsetEntry
| Type | Description |
| --- | --- |
| [CObjectId] | File id |
| Uint32 | File offset |

### STRG Chunk
This chunk contains filenames. Most files in the archive are reference by object id and don't have a filename however.

| Type | Description |
| --- | --- |
| [rstl::vector]&lt;[IResourceCollection::CNameTagEntry](#iresourcecollectioncnametagentry)&gt; | 

#### IResourceCollection::CNameTagEntry
| Type | Description |
| --- | --- |
| [CObjectTag] | Object tag |
| [rstl::string] | Filename |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CObjectTag]: DKCTF-Types#cobjecttag
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring