| Type | Description |
| --- | --- |
| [CFormDescriptor] | Form descriptor |

## CHAR Form
| Type | Description |
| --- | --- |
| [CAssetHeader] | Asset header |
| [NCharacter::SInfo](#ncharactersinfo) | Character info |
| [rstl::string] | Name |
| [CObjectId] | Skeleton file id |
| [rstl::vector]&lt;[CCharacterModelSet](#ccharactermodelset)&gt; | Character model sets |
| [rstl::vector]&lt;[CAnimationInfo](#canimationinfo)&gt; | Animation infos |
| [CAnimationIdMap](#canimationidmap) | *Only present if `flags & 0x2000`* |
| CTransitionInfo | *Only present if `flags & 0x8000`* |
| [rstl::vector]&lt;CCharacterTransformBits&gt; | *Only present if `flags & 0x4000`* |
| [rstl::vector]&lt;Int32&gt; | field_4C |
| [rstl::vector]&lt;CSkelJointSet&gt; | Skel joint sets |
| CAnimEffectResSetInfo | *Only present if `flags & 0x1000`* |
| CAnimEventData | *Only present if `flags & 0x800`* |
| CAnimStateData | *Only present if `flags & 0x400`* |
| CAnimSequenceInfoSet | *Only present if `flags & 0x200`* |
| CAnimGridInfoSet | *Only present if `flags & 0x100`* |
| CAnimRandomInfoSet | *Only present if `flags & 0x80`* |
| CAnimEffectData | *Only present if `flags & 0x40`* |
| CPASDatabase | *Only present if `flags & 0x20`* |
| CAnimCollisionPrimData | *Only present if `flags & 0x10`* |
| [CAABox] | AA box |

### NCharacter::SInfo
| Type | Description |
| --- | --- |
| Uint8 | field_0 |
| Uint8 | field_1 |
| Uint8 | field_2 |
| Uint8 | field_3 |
| Uint8 | field_4 |
| Uint8 | field_5 |
| Uint8 | field_6 |
| Uint8 | field_7 |
| Uint8 | field_8 |
| Uint8 | field_9 |
| Uint8 | field_A |
| Uint8 | field_B |
| Uint8 | field_C |
| Uint8 | field_D |
| Uint8 | field_E |
| Uint8 | field_F |
| Uint24 | Flags. This field determines which fields will be loaded later in this file. |

### CCharacterModelSet
| Type | Description |
| --- | --- |
| [rstl::string] | Name |
| [CObjectId] | [Skinned model](DKCTF-Model-Files) file id |
| [CAABox] | AA box |

### CAnimationInfo
| Type | Description |
| --- | --- |
| [rstl::string] | Name |
| [CObjectId] | File id |
| Uint32 | field_1C |
| Uint32 | field_20 |
| Uint16 | field_24 |
| Uint16 | field_26 |
| Bool | field_28 |
| [CAABox] | AA box |

### CAnimationIdMap
| Type | Description |
| --- | --- |
| [rstl::vector]&lt;Int32&gt; | Hash nodes |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAssetHeader]: DKCTF-Types#cassetheader
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[CAABox]: DKCTF-Types#caabox
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap