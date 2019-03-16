This page documents the ldr structs whose name starts with P. See [[DKCTF Ldr Types]] for more information about ldr structs.

### SLdrPIDConvergenceData
| Field | Type | Description |
| --- | --- | --- |
| `548B2A96` | [enum_1007d3b4](DKCTF-Ldr-Enums#enum_1007d3b4) | field_0 |
| `AF962EC8` | Float | field_4 |
| `F85035AA` | Float | field_8 |
| `FD35A7A8` | Float | field_C |
| `7FF32405` | Float | field_10 |

### SLdrPathControl
| Field | Type | Description |
| --- | --- | --- |
| `313745E7` | Bool | field_0 |
| `147F7523` | Bool | field_1 |
| `BD7546EB` | [enum_1005b060](DKCTF-Ldr-Enums#enum_1005b060) | field_4 |
| `5144C7E5` | [CColor4f] | field_8 |

### SLdrPathControlZipline
| Field | Type | Description |
| --- | --- | --- |
| `3ACBA082` | [SLdrMaterialType](DKCTF-Ldr-Types-(D-O)#sldrmaterialtype) | field_0 |
| `63FEFA5D` | Float | field_4 |

### SLdrPathOffset
| Field | Type | Description |
| --- | --- | --- |
| `EE178E0B` | [enum_100942e8](DKCTF-Ldr-Enums#enum_100942e8) | field_0 |
| `D951F5EE` | [CMayaSpline] | field_4 |
| `20847098` | Bool | field_34 |

### SLdrPathPositionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `08307A51` | [enum_1007c4b8](DKCTF-Ldr-Enums#enum_1007c4b8) | field_0 |
| `955695C9` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_4 |
| `29D290FE` | [CMayaSpline] | field_20 |
| `DF66D88C` | [SLdrPathOffset](DKCTF-Ldr-Types-(P)#sldrpathoffset) | field_50 |

### SLdrPendulumJumpMomentumOverride
| Field | Type | Description |
| --- | --- | --- |
| `0B030FC5` | [CMayaSpline] | field_0 |
| `CFAF27B4` | [CMayaSpline] | field_30 |

### SLdrPerformanceGroupController
| Field | Type | Description |
| --- | --- | --- |
| `0987A376` | [List]&lt;[CGuid]&gt; | field_0 |

### SLdrPhysicalControl
| Field | Type | Description |
| --- | --- | --- |
| `AAD7E315` | [enum_10006c68](DKCTF-Ldr-Enums#enum_10006c68) | field_0 |
| `0F8712F3` | [CMayaSpline] | field_4 |

### SLdrPickup
| Field | Type | Description |
| --- | --- | --- |
| `A66BEA89` | [SLdrPickupData](DKCTF-Ldr-Types-(P)#sldrpickupdata) | field_0 |
| `5D131AB9` | Bool | field_1F8 |
| `7F0E00CD` | [SLdrPickupDamageData](DKCTF-Ldr-Types-(P)#sldrpickupdamagedata) | field_1FC |
| `4B86C1C2` | [CVector3f] | field_240 |
| `AE378090` | [CVector3f] | field_24C |
| `9F82BB6C` | [CVector3f] | field_258 |

### SLdrPickupDamageData
| Field | Type | Description |
| --- | --- | --- |
| `79EBF3C4` | Bool | field_0 |
| `2FDFB59C` | [SLdrDamageInfo](DKCTF-Ldr-Types-(D-O)#sldrdamageinfo) | field_4 |
| `7F633506` | Float | field_28 |
| `90004611` | [String] | field_2C |
| `8C81BA73` | [String] | field_38 |

### SLdrPickupData
| Field | Type | Description |
| --- | --- | --- |
| `5E92BDA4` | [SLdrPlayerItem](DKCTF-Ldr-Types-(P)#sldrplayeritem) | field_0 |
| `50F5E550` | Uint32 | field_4 |
| `3721E29F` | Uint32 | field_8 |
| `94183C92` | Uint32 | field_C |
| `729E0C96` | Uint32 | field_10 |
| `6C220ACD` | Float | field_14 |
| `1B9A0AE9` | Float | field_18 |
| `786EAF71` | Float | field_1C |
| `EA48D94E` | Float | field_20 |
| `4B726A1E` | Float | field_24 |
| `ED5F6939` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_28 |
| `B0A5A868` | [CObjectId] | field_5C |
| `3E9A51EF` | [CObjectId] | field_6C |
| `889A036E` | [CObjectId] | field_7C |
| `F5BF3B48` | [CObjectId] | field_8C |
| `A65CB4EC` | [CObjectId] | field_9C |
| `A86FD367` | [CObjectId] | field_AC |
| `7F3AF146` | [CObjectId] | field_BC |
| `0CAB9607` | [CObjectId] | field_CC |
| `FAE2E3E6` | [CObjectId] | field_DC |
| `6C915E36` | [CObjectId] | field_EC |
| `C74E3210` | Uint32 | field_FC |
| `C0E52D4B` | Bool | field_100 |
| `C574F6AD` | Bool | field_101 |
| `C70E7BD4` | Bool | field_102 |
| `A8591EFF` | Bool | field_103 |
| `E756A85B` | Bool | field_104 |
| `35FB2E6A` | Bool | field_105 |
| `41A5DAAE` | Float | field_108 |
| `B13A3B27` | Bool | field_10C |
| `1C61EC5F` | Bool | field_10D |
| `53F86BC5` | Bool | field_10E |
| `BAB95890` | [CObjectId] | field_110 |
| `A07A3382` | [CObjectId] | field_120 |
| `86E542A3` | [SLdrFlyingPickupData](DKCTF-Ldr-Types-(D-O)#sldrflyingpickupdata) | field_130 |
| `66BBCED4` | Bool | field_178 |
| `95BB5AA2` | [SLdrFlyingPickupData](DKCTF-Ldr-Types-(D-O)#sldrflyingpickupdata) | field_17C |
| `3844D610` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_1C4 |

### SLdrPlatformRiderPhysicsOptions
| Field | Type | Description |
| --- | --- | --- |
| `247210E4` | Bool | field_0 |
| `28EF14FD` | Bool | field_1 |
| `7F34FDB9` | Bool | field_2 |
| `8B5008E4` | Bool | field_3 |
| `F09C3773` | [Property] | field_4 |

### SLdrPlayer
| Field | Type | Description |
| --- | --- | --- |
| `7ABE1F4E` | [SLdrPlayerConstructionData](DKCTF-Ldr-Types-(P)#sldrplayerconstructiondata) | field_0 |
| `D09B5298` | [SLdrPlayerCommonData](DKCTF-Ldr-Types-(P)#sldrplayercommondata) | field_10 |
| `3DF78DED` | [List]&lt;[Property]&gt; | field_C4 |

### SLdrPlayerActionDetector
| Field | Type | Description |
| --- | --- | --- |
| `03006563` | [List]&lt;[Property]&gt; | field_0 |
| `58276864` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_C |
| `2244AC5F` | [CVector3f] | field_14 |
| `BFD897F7` | Float | field_20 |
| `6DC4FDA8` | Bool | field_24 |
| `5CEC7917` | Bool | field_25 |

### SLdrPlayerActionHint
| Field | Type | Description |
| --- | --- | --- |
| `2B2B29B1` | [SLdrPlayerActionHintData](DKCTF-Ldr-Types-(P)#sldrplayeractionhintdata) | field_0 |

### SLdrPlayerActionHintData
| Field | Type | Description |
| --- | --- | --- |
| `A30C91E4` | [enum_1009599c](DKCTF-Ldr-Enums#enum_1009599c) | field_0 |
| `92E98C24` | Float | field_4 |
| `0D20DD06` | [SLdrPlayerActionHintFlags](DKCTF-Ldr-Types-(P)#sldrplayeractionhintflags) | field_8 |

### SLdrPlayerActionHintFlags
| Field | Type | Description |
| --- | --- | --- |
| `C535C4C3` | Bool | field_0 |
| `92997CAC` | Bool | field_1 |
| `A7F77F0C` | Bool | field_2 |
| `11AD8378` | Bool | field_3 |
| `582806C5` | Bool | field_4 |
| `03B4E782` | Bool | field_5 |
| `CA923C98` | Bool | field_6 |
| `23629AFD` | Bool | field_7 |
| `AC18D761` | Bool | field_8 |
| `A9905954` | Bool | field_9 |
| `9DAA20C6` | Bool | field_A |
| `9B8A07D2` | Bool | field_B |
| `BA7FF227` | Bool | field_C |
| `91A598E8` | Bool | field_D |
| `5BA0238C` | Bool | field_E |
| `A3EECEA4` | Bool | field_F |
| `CA0CAA8F` | Bool | field_10 |
| `A362B7D9` | Bool | field_11 |

### SLdrPlayerActor
| Field | Type | Description |
| --- | --- | --- |
| `F922A089` | [enum_10069efc](DKCTF-Ldr-Enums#enum_10069efc) | field_0 |
| `A1DF5371` | Bool | field_4 |
| `75DB43DE` | Bool | field_5 |
| `666E4C00` | Bool | field_6 |
| `D4E9D725` | Bool | field_7 |
| `AFBE8FDC` | Bool | field_8 |
| `D6FB8840` | Bool | field_9 |

### SLdrPlayerAlternateSkinData
| Field | Type | Description |
| --- | --- | --- |
| `79926567` | [String] | field_0 |
| `10A3AF57` | [String] | field_C |
| `D686854B` | [String] | field_18 |
| `F611DFBB` | [String] | field_24 |

### SLdrPlayerAnimationData
| Field | Type | Description |
| --- | --- | --- |
| `6DD3F9CB` | [SLdrModelLightingData](DKCTF-Ldr-Types-(D-O)#sldrmodellightingdata) | field_0 |
| `DE127A04` | [Property] | field_1C |
| `7EB4CA2F` | [CObjectId] | field_24 |
| `C74B0886` | Float | field_34 |

### SLdrPlayerAttackBounceData
| Field | Type | Description |
| --- | --- | --- |
| `E84A9C99` | Float | field_0 |
| `194AC3C9` | Float | field_4 |
| `B632BB8E` | [CObjectId] | field_8 |
| `DF7D6B20` | [CObjectId] | field_18 |
| `B719D2D5` | [CObjectId] | field_28 |
| `85B02554` | [CObjectId] | field_38 |
| `AD1D914C` | [CObjectId] | field_48 |

### SLdrPlayerBarrelCannonData
| Field | Type | Description |
| --- | --- | --- |
| `9432A709` | [String] | field_0 |
| `2B8E4DAD` | Float | field_C |
| `ACE46DA5` | Float | field_10 |
| `9D96CACF` | [CObjectId] | field_14 |
| `86EC1C91` | [CObjectId] | field_24 |
| `EEE7EA49` | [CObjectId] | field_34 |
| `8EDCD303` | [CObjectId] | field_44 |
| `8D0E4D02` | Float | field_54 |
| `F01FA843` | Float | field_58 |
| `6D883E40` | [CVector3f] | field_5C |
| `CF6B5500` | [SLdrPlayerAttackBounceData](DKCTF-Ldr-Types-(P)#sldrplayerattackbouncedata) | field_68 |
| `F688CA33` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_C0 |

### SLdrPlayerBasicMovementData
| Field | Type | Description |
| --- | --- | --- |
| `77E4F858` | Bool | field_0 |
| `150B2086` | Float | field_4 |
| `4F7DEDF2` | Float | field_8 |
| `184D4D7C` | Bool | field_C |
| `FCD40528` | Float | field_10 |
| `6F7A7998` | Float | field_14 |
| `0853F6AD` | Float | field_18 |
| `E5536796` | Float | field_1C |
| `007ED5F1` | Float | field_20 |
| `435A0DDD` | Float | field_24 |
| `79AD46B4` | Float | field_28 |
| `C79DD1E1` | Float | field_2C |
| `259EC93A` | Float | field_30 |
| `E79E9527` | Float | field_34 |
| `55AB9323` | Float | field_38 |
| `54D12135` | Float | field_3C |
| `E4DF5BE2` | Float | field_40 |
| `E58E3BDD` | Float | field_44 |
| `3AF92953` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_48 |
| `57B986FC` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_7C |
| `451FAD6E` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_B0 |

### SLdrPlayerBopAnimThresholds
| Field | Type | Description |
| --- | --- | --- |
| `4A64C29B` | Uint32 | field_0 |

### SLdrPlayerCharactersBitField
| Field | Type | Description |
| --- | --- | --- |
| `9FFCEC57` | Bool | field_0 |
| `210D3D3A` | Bool | field_1 |
| `DD7A5061` | Bool | field_2 |
| `7B2E7CAA` | Bool | field_3 |
| `3554117A` | Bool | field_4 |
| `79A846BA` | Bool | field_5 |
| `97BB876A` | Bool | field_6 |

### SLdrPlayerClingData
| Field | Type | Description |
| --- | --- | --- |
| `17FF747A` | Float | field_0 |
| `0DE7D8EC` | [CMayaSpline] | field_4 |
| `0609EA6D` | [CMayaSpline] | field_34 |
| `593C6818` | [CMayaSpline] | field_64 |
| `B0E14293` | Float | field_94 |
| `900115DF` | Float | field_98 |
| `5D738B0F` | Float | field_9C |
| `90EF4331` | Float | field_A0 |
| `95077D7B` | Float | field_A4 |
| `0141C248` | Float | field_A8 |
| `E0182A94` | Float | field_AC |
| `783E4921` | Float | field_B0 |
| `2C9FF7A8` | Float | field_B4 |
| `C0611B38` | Float | field_B8 |
| `699314FF` | Float | field_BC |
| `DF37B7EB` | Float | field_C0 |
| `84EFDE66` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_C4 |
| `1E7C9E9B` | [CVector3f] | field_F8 |
| `773BD682` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_104 |
| `39590F4D` | [CVector3f] | field_138 |
| `691145EA` | [CObjectId] | field_144 |
| `692BF0D6` | Float | field_154 |

### SLdrPlayerCommonData
| Field | Type | Description |
| --- | --- | --- |
| `42C5FFF1` | Float | field_0 |
| `D8EDCB94` | [SLdrPlayerType](DKCTF-Ldr-Types-(P)#sldrplayertype) | field_4 |
| `46C6EC14` | Float | field_8 |
| `F4517CDC` | Float | field_C |
| `45334EED` | Float | field_10 |
| `A8DDFD2F` | Float | field_14 |
| `03730ADF` | Bool | field_18 |
| `1E83BF24` | Bool | field_19 |
| `B2781E64` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_1C |
| `85DD6D00` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_50 |
| `87F71167` | [SLdrPlayerAlternateSkinData](DKCTF-Ldr-Types-(P)#sldrplayeralternateskindata) | field_84 |

### SLdrPlayerConstructionData
| Field | Type | Description |
| --- | --- | --- |
| `731D9C2E` | [CObjectId] | field_0 |

### SLdrPlayerCrouchData
| Field | Type | Description |
| --- | --- | --- |
| `2B8B047B` | Float | field_0 |
| `0B0552AF` | Float | field_4 |
| `DF5CB657` | Float | field_8 |
| `C2D5D21E` | Float | field_C |

### SLdrPlayerFlutterJumpData
| Field | Type | Description |
| --- | --- | --- |
| `56347502` | Float | field_0 |
| `FACF7AB3` | [CMayaSpline] | field_4 |
| `E238120F` | [CMayaSpline] | field_34 |
| `29A7E770` | [CMayaSpline] | field_64 |
| `E73EAA64` | Float | field_94 |
| `186B5281` | Float | field_98 |
| `0E793B55` | Float | field_9C |
| `C6FBBE91` | Float | field_A0 |
| `04976896` | Float | field_A4 |

### SLdrPlayerGameoverData
| Field | Type | Description |
| --- | --- | --- |
| `68721502` | Bool | field_0 |
| `E1B48DB9` | Float | field_4 |
| `7D7DFCBD` | Bool | field_8 |
| `90F9B7C8` | Bool | field_9 |
| `35690B74` | Float | field_C |
| `E2639A98` | Float | field_10 |
| `B346FE77` | Float | field_14 |

### SLdrPlayerGrabData
| Field | Type | Description |
| --- | --- | --- |
| `140BBE58` | [CVector3f] | field_0 |
| `7844CE7E` | [CVector3f] | field_C |
| `FB10B191` | Float | field_18 |
| `F4F0F896` | [CVector3f] | field_1C |
| `019257F0` | Float | field_28 |
| `36E57579` | Float | field_2C |
| `F56C9894` | [CVector3f] | field_30 |
| `70B6CF4F` | [CVector3f] | field_3C |
| `2FA19622` | [String] | field_48 |
| `3ECB9383` | Bool | field_54 |
| `DBCD683D` | Float | field_58 |

### SLdrPlayerGreenBalloonData
| Field | Type | Description |
| --- | --- | --- |
| `5DAC0ABA` | Float | field_0 |
| `196556EA` | Float | field_4 |
| `20166FB6` | Float | field_8 |
| `7C64B331` | Float | field_C |
| `C3311A1E` | Float | field_10 |
| `583146AA` | Float | field_14 |
| `0990564C` | Float | field_18 |
| `BFA47E1F` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_1C |

### SLdrPlayerGroundPoundData
| Field | Type | Description |
| --- | --- | --- |
| `F0353907` | [CVector3f] | field_0 |
| `FA795E36` | Float | field_C |
| `FF2C64D3` | Float | field_10 |
| `F45D9BF6` | Float | field_14 |
| `C659FE64` | Float | field_18 |
| `B0827234` | Float | field_1C |
| `2373E873` | Float | field_20 |
| `478B696A` | [SLdrWindWakerImpulseData](DKCTF-Ldr-Types-(Q-Z)#sldrwindwakerimpulsedata) | field_24 |

### SLdrPlayerHealthData
| Field | Type | Description |
| --- | --- | --- |
| `1058D7D2` | Float | field_0 |
| `FD3A6072` | Float | field_4 |
| `ABE5C6A0` | [SLdrDamageVulnerability](DKCTF-Ldr-Types-(D-O)#sldrdamagevulnerability) | field_8 |
| `27A9C332` | [CObjectId] | field_40 |

### SLdrPlayerIndexBitField
| Field | Type | Description |
| --- | --- | --- |
| `1CB96677` | Bool | field_0 |
| `D49720FE` | Bool | field_1 |

### SLdrPlayerItem
| Field | Type | Description |
| --- | --- | --- |
| `0FD61638` | [enum_1001326c](DKCTF-Ldr-Enums#enum_1001326c) | field_0 |

### SLdrPlayerJumpAnimWeights
| Field | Type | Description |
| --- | --- | --- |
| `96791D25` | Uint32 | field_0 |
| `F264F500` | Float | field_4 |
| `BAA79CF0` | Float | field_8 |
| `435F1C1E` | Float | field_C |
| `2E83DA78` | Float | field_10 |
| `68BA424B` | Float | field_14 |
| `62AE003D` | Float | field_18 |
| `C1BBEA18` | Float | field_1C |
| `77210556` | Float | field_20 |
| `DFEB4191` | Float | field_24 |
| `37422511` | Float | field_28 |

### SLdrPlayerJumpData
| Field | Type | Description |
| --- | --- | --- |
| `6E64CF41` | [SLdrPlayerJumpHeights](DKCTF-Ldr-Types-(P)#sldrplayerjumpheights) | field_0 |
| `E5FC9360` | Float | field_60 |
| `7E167180` | Float | field_64 |
| `DF17CEBA` | Float | field_68 |
| `575D7CC8` | Float | field_6C |
| `863BAB71` | Float | field_70 |
| `C5869256` | Float | field_74 |
| `493B0A6B` | Float | field_78 |
| `CF839871` | Float | field_7C |
| `516959B5` | Float | field_80 |
| `FB8ED84E` | Bool | field_84 |

### SLdrPlayerJumpHeights
| Field | Type | Description |
| --- | --- | --- |
| `9830E488` | Float | field_0 |
| `F467F53C` | Float | field_4 |
| `EA0A2882` | [SLdrPlayerAttackBounceData](DKCTF-Ldr-Types-(P)#sldrplayerattackbouncedata) | field_8 |

### SLdrPlayerKeyframe
| Field | Type | Description |
| --- | --- | --- |
| `4F8A0870` | Bool | field_0 |
| `73255ADF` | Bool | field_1 |
| `ECC32E91` | Bool | field_2 |
| `2A791EB7` | Bool | field_3 |
| `2A23A734` | Bool | field_4 |
| `521999C3` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_8 |
| `03DA1AC2` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_34 |
| `AD78DD76` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_60 |
| `8F5F033A` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_8C |
| `E24ABD90` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_B8 |
| `BE259D7B` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_E4 |
| `A2924A95` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_110 |
| `7CC000A3` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_13C |
| `6CEC03C2` | [SLdrPlayerKeyframeAnimationInfo](DKCTF-Ldr-Types-(P)#sldrplayerkeyframeanimationinfo) | field_168 |

### SLdrPlayerKeyframeAnimationInfo
| Field | Type | Description |
| --- | --- | --- |
| `E1A409A9` | [CObjectId] | field_0 |
| `3BA6420F` | [String] | field_10 |
| `9D2E3236` | Bool | field_1C |
| `9C8C32F1` | Bool | field_1D |
| `42F19A29` | Float | field_20 |
| `A5D0D2AC` | Bool | field_24 |
| `AD6CE67F` | Float | field_28 |

### SLdrPlayerLedgeAvoidanceForce
| Field | Type | Description |
| --- | --- | --- |
| `1018F01A` | Float | field_0 |
| `87A90404` | Float | field_4 |
| `9C826B60` | Float | field_8 |
| `F3F6ECFF` | Float | field_C |

### SLdrPlayerMeleeData
| Field | Type | Description |
| --- | --- | --- |
| `6E1F69BA` | Bool | field_0 |
| `4CC29320` | Bool | field_1 |
| `A0D4C6E4` | [CObjectId] | field_4 |
| `6C0B41D8` | [CObjectId] | field_14 |
| `551A124A` | [CObjectId] | field_24 |

### SLdrPlayerModuleActionHintData
This struct does not have any fields

### SLdrPlayerModuleAnimationData
| Field | Type | Description |
| --- | --- | --- |
| `70694610` | [SLdrPlayerAnimationData](DKCTF-Ldr-Types-(P)#sldrplayeranimationdata) | field_0 |

### SLdrPlayerModuleBarrelCannonData
| Field | Type | Description |
| --- | --- | --- |
| `962E7D4C` | [SLdrPlayerBarrelCannonData](DKCTF-Ldr-Types-(P)#sldrplayerbarrelcannondata) | field_0 |

### SLdrPlayerModuleBasicMovementData
This struct does not have any fields

### SLdrPlayerModuleCharacterMovementData
| Field | Type | Description |
| --- | --- | --- |
| `B4FD1195` | [SLdrPlayerBasicMovementData](DKCTF-Ldr-Types-(P)#sldrplayerbasicmovementdata) | field_0 |

### SLdrPlayerModuleClingData
| Field | Type | Description |
| --- | --- | --- |
| `161A1900` | [SLdrPlayerClingData](DKCTF-Ldr-Types-(P)#sldrplayerclingdata) | field_0 |

### SLdrPlayerModuleControllerData
| Field | Type | Description |
| --- | --- | --- |
| `E2A8B759` | Uint32 | field_0 |

### SLdrPlayerModuleCrouchData
| Field | Type | Description |
| --- | --- | --- |
| `FE260E4B` | [SLdrPlayerCrouchData](DKCTF-Ldr-Types-(P)#sldrplayercrouchdata) | field_0 |

### SLdrPlayerModuleFlutterJumpData
| Field | Type | Description |
| --- | --- | --- |
| `F63BE403` | [SLdrPlayerFlutterJumpData](DKCTF-Ldr-Types-(P)#sldrplayerflutterjumpdata) | field_0 |

### SLdrPlayerModuleGrabData
| Field | Type | Description |
| --- | --- | --- |
| `50009833` | [SLdrPlayerGrabData](DKCTF-Ldr-Types-(P)#sldrplayergrabdata) | field_0 |

### SLdrPlayerModuleGreenBalloonData
| Field | Type | Description |
| --- | --- | --- |
| `A4643032` | [SLdrPlayerGreenBalloonData](DKCTF-Ldr-Types-(P)#sldrplayergreenballoondata) | field_0 |

### SLdrPlayerModuleGroundPoundData
| Field | Type | Description |
| --- | --- | --- |
| `AD9C10C5` | [SLdrPlayerGroundPoundData](DKCTF-Ldr-Types-(P)#sldrplayergroundpounddata) | field_0 |
| `5D08589E` | [SLdrPlayerGroundPoundData](DKCTF-Ldr-Types-(P)#sldrplayergroundpounddata) | field_94 |

### SLdrPlayerModuleHeadTrackingData
| Field | Type | Description |
| --- | --- | --- |
| `9E86AD76` | [String] | field_0 |

### SLdrPlayerModuleHealthData
| Field | Type | Description |
| --- | --- | --- |
| `A67F449A` | [SLdrPlayerHealthData](DKCTF-Ldr-Types-(P)#sldrplayerhealthdata) | field_0 |

### SLdrPlayerModuleJumpData
| Field | Type | Description |
| --- | --- | --- |
| `7338B603` | [SLdrPlayerJumpData](DKCTF-Ldr-Types-(P)#sldrplayerjumpdata) | field_0 |
| `9E415AE6` | [SLdrPlayerJumpAnimWeights](DKCTF-Ldr-Types-(P)#sldrplayerjumpanimweights) | field_88 |
| `9E42AC17` | [SLdrPlayerBopAnimThresholds](DKCTF-Ldr-Types-(P)#sldrplayerbopanimthresholds) | field_B4 |

### SLdrPlayerModuleJumpUpLedgeData
This struct does not have any fields

### SLdrPlayerModuleKnockbackData
This struct does not have any fields

### SLdrPlayerModuleMeleeData
| Field | Type | Description |
| --- | --- | --- |
| `5DEF0303` | [SLdrPlayerMeleeData](DKCTF-Ldr-Types-(P)#sldrplayermeleedata) | field_0 |

### SLdrPlayerModuleMineCartData
| Field | Type | Description |
| --- | --- | --- |
| `05F07C5C` | [SLdrMineCartData](DKCTF-Ldr-Types-(D-O)#sldrminecartdata) | field_0 |
| `469D814A` | [SLdrMineCartSoundData](DKCTF-Ldr-Types-(D-O)#sldrminecartsounddata) | field_88 |

### SLdrPlayerModuleMountData
| Field | Type | Description |
| --- | --- | --- |
| `2C17341B` | [SLdrPlayerMountData](DKCTF-Ldr-Types-(P)#sldrplayermountdata) | field_0 |
| `961AC7D3` | [SLdrPlayerMountRiderList](DKCTF-Ldr-Types-(P)#sldrplayermountriderlist) | field_28 |

### SLdrPlayerModuleMultiKillRewardData
| Field | Type | Description |
| --- | --- | --- |
| `75A75CC5` | [SLdrPlayerMultiKillRewardData](DKCTF-Ldr-Types-(P)#sldrplayermultikillrewarddata) | field_0 |

### SLdrPlayerModuleOffscreenIndicatorData
| Field | Type | Description |
| --- | --- | --- |
| `FA737F93` | [SLdrPlayerOffscreenData](DKCTF-Ldr-Types-(P)#sldrplayeroffscreendata) | field_0 |

### SLdrPlayerModulePeanutGunData
| Field | Type | Description |
| --- | --- | --- |
| `F5602BA9` | [SLdrPlayerPeanutGunData](DKCTF-Ldr-Types-(P)#sldrplayerpeanutgundata) | field_0 |

### SLdrPlayerModulePeriodicAdditiveAnimationData
| Field | Type | Description |
| --- | --- | --- |
| `F9B344FB` | [SLdrPlayerPeriodicAdditiveAnimationData](DKCTF-Ldr-Types-(P)#sldrplayerperiodicadditiveanimationdata) | field_0 |

### SLdrPlayerModulePogoStickData
| Field | Type | Description |
| --- | --- | --- |
| `8F5DDF91` | [SLdrPlayerPogoStickData](DKCTF-Ldr-Types-(P)#sldrplayerpogostickdata) | field_0 |

### SLdrPlayerModuleRambiControllerData
| Field | Type | Description |
| --- | --- | --- |
| `F3A41967` | [SLdrRambiControllerData](DKCTF-Ldr-Types-(Q-Z)#sldrrambicontrollerdata) | field_0 |

### SLdrPlayerModuleRiseFromTheGraveData
| Field | Type | Description |
| --- | --- | --- |
| `058D7780` | [CObjectId] | field_0 |
| `3A608D50` | [CObjectId] | field_10 |
| `E4EFCE80` | Float | field_20 |

### SLdrPlayerModuleRocketBarrelData
| Field | Type | Description |
| --- | --- | --- |
| `6CF91EA3` | [SLdrRocketBarrelThrustData](DKCTF-Ldr-Types-(Q-Z)#sldrrocketbarrelthrustdata) | field_0 |
| `58475B03` | [SLdrRocketBarrelWakeData](DKCTF-Ldr-Types-(Q-Z)#sldrrocketbarrelwakedata) | field_1A8 |
| `579F772B` | Float | field_258 |

### SLdrPlayerModuleRollData
| Field | Type | Description |
| --- | --- | --- |
| `80469737` | [SLdrPlayerRollData](DKCTF-Ldr-Types-(P)#sldrplayerrolldata) | field_0 |

### SLdrPlayerModuleShieldData
| Field | Type | Description |
| --- | --- | --- |
| `FEABC015` | [SLdrPlayerShieldData](DKCTF-Ldr-Types-(P)#sldrplayershielddata) | field_0 |

### SLdrPlayerModuleSlaveData
| Field | Type | Description |
| --- | --- | --- |
| `EDEB4CB7` | [SLdrPlayerSlaveData](DKCTF-Ldr-Types-(P)#sldrplayerslavedata) | field_0 |

### SLdrPlayerModuleSlideData
| Field | Type | Description |
| --- | --- | --- |
| `233227FA` | [SLdrPlayerSlideData](DKCTF-Ldr-Types-(P)#sldrplayerslidedata) | field_0 |

### SLdrPlayerModuleSpecialContactDamageData
This struct does not have any fields

### SLdrPlayerModuleSplineAdvancementData
| Field | Type | Description |
| --- | --- | --- |
| `0EDDE5D9` | [SLdrPlayerSplineAdvancementData](DKCTF-Ldr-Types-(P)#sldrplayersplineadvancementdata) | field_0 |

### SLdrPlayerModuleStalledDescentData
| Field | Type | Description |
| --- | --- | --- |
| `003B3A34` | [SLdrPlayerStalledDescentData](DKCTF-Ldr-Types-(P)#sldrplayerstalleddescentdata) | field_0 |

### SLdrPlayerModuleSuperCombinedAbilityData
| Field | Type | Description |
| --- | --- | --- |
| `B379DD3D` | [SLdrSuperCombinedAbilityData](DKCTF-Ldr-Types-(Q-Z)#sldrsupercombinedabilitydata) | field_0 |

### SLdrPlayerModuleSwimmingBreastStrokeData
| Field | Type | Description |
| --- | --- | --- |
| `E79D29A3` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_0 |

### SLdrPlayerModuleSwimmingData
| Field | Type | Description |
| --- | --- | --- |
| `8573AB20` | Float | field_0 |
| `12EC9DEF` | [String] | field_4 |
| `7F30F782` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_10 |
| `7292AA35` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_B0 |
| `DA9574AB` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_150 |
| `90ACBECC` | [SLdrPlayerSwimCollisionData](DKCTF-Ldr-Types-(P)#sldrplayerswimcollisiondata) | field_1B4 |
| `BA9F32E4` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_1C0 |
| `B81C714A` | [CVector3f] | field_1F4 |
| `149E977B` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_200 |
| `C3803BB0` | [CVector3f] | field_234 |
| `719AEE46` | [CObjectId] | field_240 |
| `BF78AB9B` | [CObjectId] | field_250 |

### SLdrPlayerModuleSwimmingJetBoostData
| Field | Type | Description |
| --- | --- | --- |
| `F7ED2FD2` | Bool | field_0 |
| `1BFDD0C7` | [enum_10017488](DKCTF-Ldr-Enums#enum_10017488) | field_4 |
| `D0DB765F` | [CMayaSpline] | field_8 |
| `81147656` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_38 |

### SLdrPlayerModuleSwimmingPropellerData
| Field | Type | Description |
| --- | --- | --- |
| `F884A9B7` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_0 |

### SLdrPlayerModuleSwimmingSpinData
| Field | Type | Description |
| --- | --- | --- |
| `6BBADB85` | [CVector3f] | field_0 |
| `7EE194D5` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_C |
| `9AD455F9` | [CObjectId] | field_70 |
| `E69B6568` | [CObjectId] | field_80 |

### SLdrPlayerModuleSwimmingStaticSpinData
| Field | Type | Description |
| --- | --- | --- |
| `BA0255F9` | [CVector3f] | field_0 |
| `670C02F8` | [SLdrPlayerSwimMovementData](DKCTF-Ldr-Types-(P)#sldrplayerswimmovementdata) | field_C |
| `2E90A6E7` | [CObjectId] | field_70 |
| `6AD75600` | [CObjectId] | field_80 |

### SLdrPlayerModuleSwingData
| Field | Type | Description |
| --- | --- | --- |
| `9225A242` | [SLdrPlayerSwingData](DKCTF-Ldr-Types-(P)#sldrplayerswingdata) | field_0 |

### SLdrPlayerModuleTeleportData
| Field | Type | Description |
| --- | --- | --- |
| `7D025BD4` | [SLdrPlayerTeleportData](DKCTF-Ldr-Types-(P)#sldrplayerteleportdata) | field_0 |

### SLdrPlayerModuleTerrainAlignmentData
| Field | Type | Description |
| --- | --- | --- |
| `9D73310F` | [SLdrPlayerTerrainAlignmentData](DKCTF-Ldr-Types-(P)#sldrplayerterrainalignmentdata) | field_0 |

### SLdrPlayerModuleTireData
| Field | Type | Description |
| --- | --- | --- |
| `4B1CC855` | [SLdrPlayerTireInteractionData](DKCTF-Ldr-Types-(P)#sldrplayertireinteractiondata) | field_0 |

### SLdrPlayerModuleZiplineData
| Field | Type | Description |
| --- | --- | --- |
| `9F5C3398` | [SLdrPlayerZiplineData](DKCTF-Ldr-Types-(P)#sldrplayerziplinedata) | field_0 |

### SLdrPlayerMountData
| Field | Type | Description |
| --- | --- | --- |
| `5B18CD55` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_0 |
| `604BD764` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_7 |
| `928831C2` | Bool | field_E |
| `24EBBFCD` | Bool | field_F |
| `AA970020` | Bool | field_10 |
| `C3212C64` | Bool | field_11 |
| `2B46A128` | Bool | field_12 |
| `35E1E509` | Float | field_14 |
| `25241944` | Float | field_18 |
| `0D72C3B4` | Float | field_1C |
| `3C0A22CC` | Bool | field_20 |
| `FDF785C5` | Bool | field_21 |
| `C3FD4FDC` | Bool | field_22 |
| `CE0CA7AA` | Bool | field_23 |
| `814E21DD` | Bool | field_24 |

### SLdrPlayerMountRiderData
| Field | Type | Description |
| --- | --- | --- |
| `C8B5CDCB` | [SLdrPlayerType](DKCTF-Ldr-Types-(P)#sldrplayertype) | field_0 |
| `16EFC895` | [String] | field_4 |
| `E8D779EC` | [String] | field_10 |
| `99B56A9A` | Bool | field_1C |
| `2F7067A7` | Bool | field_1D |
| `78207CD5` | Bool | field_1E |
| `25A5AC22` | Bool | field_1F |
| `549A8247` | Uint32 | field_20 |
| `5C901BA9` | Float | field_24 |

### SLdrPlayerMountRiderList
| Field | Type | Description |
| --- | --- | --- |
| `B3BF0942` | Uint32 | field_0 |
| `CC0B5B0F` | Uint32 | field_4 |
| `D7EEFFCC` | [SLdrPlayerMountRiderData](DKCTF-Ldr-Types-(P)#sldrplayermountriderdata) | field_8 |
| `37FDF041` | [SLdrPlayerMountRiderData](DKCTF-Ldr-Types-(P)#sldrplayermountriderdata) | field_30 |
| `63B9E0AD` | [SLdrPlayerMountRiderData](DKCTF-Ldr-Types-(P)#sldrplayermountriderdata) | field_58 |
| `02CA6E43` | [SLdrPlayerMountRiderData](DKCTF-Ldr-Types-(P)#sldrplayermountriderdata) | field_80 |

### SLdrPlayerMovementControls
| Field | Type | Description |
| --- | --- | --- |
| `E721B25B` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_0 |
| `12BE0902` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_88 |
| `5E79D10C` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_110 |
| `97843DE5` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_198 |
| `908F1F66` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_220 |
| `599DFF3D` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_2A8 |
| `C6255474` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_330 |
| `1EB28FF3` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_3B8 |
| `108D9918` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_440 |
| `61580041` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_4C8 |
| `A18F50F2` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_550 |
| `2FEA08B0` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_5D8 |
| `941B3777` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_660 |
| `72C748DD` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_6E8 |
| `AF956B73` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_770 |
| `77031C13` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_7F8 |
| `3E73F38B` | [SLdrCommandControls](DKCTF-Ldr-Types-(A-C)#sldrcommandcontrols) | field_880 |

### SLdrPlayerMovementParameters
| Field | Type | Description |
| --- | --- | --- |
| `A5A80B2B` | Float | field_0 |
| `AB43FDE9` | Float | field_4 |
| `0DB9CC20` | Float | field_8 |
| `720B76E5` | Float | field_C |
| `619B09A9` | Float | field_10 |
| `36066FB4` | Float | field_14 |
| `D9BA2208` | Float | field_18 |
| `2BCB63F3` | Float | field_1C |
| `D450A119` | Float | field_20 |
| `61590275` | Float | field_24 |
| `3DA12783` | Float | field_28 |

### SLdrPlayerMultiKillRewardData
| Field | Type | Description |
| --- | --- | --- |
| `7C8E9D07` | [CMayaSpline] | field_0 |
| `773FA8A3` | [SLdrPlayerMultiKillRewardTierData](DKCTF-Ldr-Types-(P)#sldrplayermultikillrewardtierdata) | field_30 |
| `BADF4A10` | [SLdrPlayerMultiKillRewardTierData](DKCTF-Ldr-Types-(P)#sldrplayermultikillrewardtierdata) | field_BC |
| `2E1E142F` | [SLdrPlayerMultiKillRewardSoundData](DKCTF-Ldr-Types-(P)#sldrplayermultikillrewardsounddata) | field_148 |

### SLdrPlayerMultiKillRewardSoundData
| Field | Type | Description |
| --- | --- | --- |
| `D4128740` | [CObjectId] | field_0 |
| `DCC4F2C7` | [CObjectId] | field_10 |
| `52C5C74C` | [CObjectId] | field_20 |
| `C6A3BA54` | [CObjectId] | field_30 |
| `7B2BF8BB` | [CObjectId] | field_40 |
| `9D8E4B74` | [CObjectId] | field_50 |
| `564E9347` | [CObjectId] | field_60 |
| `EA0555FD` | [CObjectId] | field_70 |

### SLdrPlayerMultiKillRewardTierData
| Field | Type | Description |
| --- | --- | --- |
| `0E477EF3` | [SLdrPlayerItem](DKCTF-Ldr-Types-(P)#sldrplayeritem) | field_0 |
| `978221CB` | Uint32 | field_4 |
| `057A4BF9` | Uint32 | field_8 |
| `25DADDC7` | Uint32 | field_C |
| `B8D1D2B1` | Float | field_10 |
| `6F5F5184` | Float | field_14 |
| `225580AC` | [CObjectId] | field_18 |
| `9B71AFF0` | [CObjectId] | field_28 |
| `79DBCEF3` | [String] | field_38 |
| `F992B8DF` | [CObjectId] | field_44 |
| `EFD13E86` | [CObjectId] | field_54 |
| `B8C2DF53` | [SLdrModelLightingData](DKCTF-Ldr-Types-(D-O)#sldrmodellightingdata) | field_64 |
| `13DB8BD2` | [List]&lt;[SLdrMaterialDataOverride](DKCTF-Ldr-Types-(D-O)#sldrmaterialdataoverride)&gt; | field_80 |

### SLdrPlayerOffscreenData
| Field | Type | Description |
| --- | --- | --- |
| `EDA6126E` | Float | field_0 |
| `697E4A7C` | Float | field_4 |
| `E3F0F705` | Uint32 | field_8 |
| `5658A5B3` | Uint32 | field_C |
| `12C4A47A` | [CObjectId] | field_10 |
| `2A9141E7` | [CObjectId] | field_20 |
| `90E70F35` | [SLdrPlayerOffscreenIndicatorTextData](DKCTF-Ldr-Types-(P)#sldrplayeroffscreenindicatortextdata) | field_30 |
| `74812F08` | [SLdrPlayerOffscreenIndicatorIconData](DKCTF-Ldr-Types-(P)#sldrplayeroffscreenindicatoricondata) | field_70 |

### SLdrPlayerOffscreenIndicatorIconData
| Field | Type | Description |
| --- | --- | --- |
| `527BFCFF` | [CObjectId] | field_0 |
| `2C36E9B7` | [SLdrPlayerOffscreenIndicatorRect](DKCTF-Ldr-Types-(P)#sldrplayeroffscreenindicatorrect) | field_10 |

### SLdrPlayerOffscreenIndicatorRect
| Field | Type | Description |
| --- | --- | --- |
| `4C6D583D` | Uint32 | field_0 |
| `0E0787FE` | Uint32 | field_4 |
| `A138ECE6` | Bool | field_8 |
| `60434E43` | Uint32 | field_C |
| `FAB624B4` | Uint32 | field_10 |

### SLdrPlayerOffscreenIndicatorTextData
| Field | Type | Description |
| --- | --- | --- |
| `40DF3CEA` | [CColor4f] | field_0 |
| `E3D0C9F8` | [SLdrSimpleFont](DKCTF-Ldr-Types-(Q-Z)#sldrsimplefont) | field_10 |
| `D73C63EB` | [SLdrPlayerOffscreenIndicatorRect](DKCTF-Ldr-Types-(P)#sldrplayeroffscreenindicatorrect) | field_2C |

### SLdrPlayerPeanutGunData
| Field | Type | Description |
| --- | --- | --- |
| `97AD2B50` | Bool | field_0 |
| `1583BE03` | Float | field_4 |
| `D08E280D` | Bool | field_8 |
| `6BEF6B14` | Bool | field_9 |
| `099CD373` | Bool | field_A |
| `00C8768D` | [String] | field_C |
| `2B95349A` | [String] | field_18 |
| `6684795C` | [String] | field_24 |
| `6A05E002` | Bool | field_30 |

### SLdrPlayerPeriodicAdditiveAnimationData
| Field | Type | Description |
| --- | --- | --- |
| `1893E575` | Float | field_0 |
| `CB8672D5` | Float | field_4 |
| `9D4BB60E` | [String] | field_8 |

### SLdrPlayerPogoStickData
| Field | Type | Description |
| --- | --- | --- |
| `B0A0F80C` | Float | field_0 |
| `A6D59FC5` | [SLdrPlayerJumpHeights](DKCTF-Ldr-Types-(P)#sldrplayerjumpheights) | field_4 |
| `00C95C9B` | [CObjectId] | field_64 |

### SLdrPlayerProxy
| Field | Type | Description |
| --- | --- | --- |
| `86CA69F4` | Bool | field_0 |
| `E199ECCF` | Bool | field_1 |
| `E51722C6` | Bool | field_2 |
| `FA6509A8` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_3 |
| `52A9DA2A` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_A |
| `E0D8749C` | Float | field_14 |
| `35370CBD` | Float | field_18 |
| `95B93F00` | Float | field_1C |
| `9B2B2FA4` | Float | field_20 |
| `0DF0BD33` | Float | field_24 |
| `F9253EB1` | Uint32 | field_28 |

### SLdrPlayerRespawn
| Field | Type | Description |
| --- | --- | --- |
| `D8A53275` | Bool | field_0 |
| `ACF911EB` | Float | field_4 |
| `8C13A2CA` | Bool | field_8 |
| `B1C02D18` | [SLdrPlayerRespawnData](DKCTF-Ldr-Types-(P)#sldrplayerrespawndata) | field_C |
| `1CE9EDBE` | [SLdrPlayerGameoverData](DKCTF-Ldr-Types-(P)#sldrplayergameoverdata) | field_38 |
| `7BCBD2C1` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_50 |
| `286A9786` | [String] | field_6C |
| `B9E90866` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_78 |
| `9E40BE9C` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_94 |
| `095803A0` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_B0 |
| `2D8B8A88` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_CC |
| `643CCCBC` | [SLdrCharacterAnimationSet](DKCTF-Ldr-Types-(A-C)#sldrcharacteranimationset) | field_E8 |
| `53EBDFE4` | [List]&lt;[CGuid]&gt; | field_104 |

### SLdrPlayerRespawnData
| Field | Type | Description |
| --- | --- | --- |
| `639B32C0` | Bool | field_0 |
| `7BE6DDA1` | Float | field_4 |
| `13462118` | Float | field_8 |
| `2E214F22` | Float | field_C |
| `D74606AC` | Float | field_10 |
| `9C7D3AD6` | Float | field_14 |
| `8376E189` | Float | field_18 |
| `F1404A08` | [CObjectId] | field_1C |

### SLdrPlayerRollData
| Field | Type | Description |
| --- | --- | --- |
| `B30D04F8` | [CVector3f] | field_0 |
| `E89F00C4` | Float | field_C |
| `91CAE8CB` | Float | field_10 |
| `A1DF6BC7` | Float | field_14 |
| `57A6B878` | Float | field_18 |
| `BC31C19B` | Float | field_1C |
| `DCDE846F` | [SLdrPlayerAttackBounceData](DKCTF-Ldr-Types-(P)#sldrplayerattackbouncedata) | field_20 |
| `0172DE32` | Float | field_78 |
| `8EE1D32E` | Float | field_7C |
| `6D99D348` | Float | field_80 |
| `8606A0C0` | Float | field_84 |
| `AB58C82D` | Float | field_88 |
| `04867906` | [CObjectId] | field_8C |

### SLdrPlayerShieldData
| Field | Type | Description |
| --- | --- | --- |
| `61A4DC91` | Float | field_0 |
| `630E3BAE` | Float | field_4 |
| `CC2CB831` | Float | field_8 |

### SLdrPlayerSlaveData
| Field | Type | Description |
| --- | --- | --- |
| `5665012F` | Float | field_0 |
| `36B98734` | Float | field_4 |
| `5B5CC29F` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_8 |
| `422004C6` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_F |

### SLdrPlayerSlideData
| Field | Type | Description |
| --- | --- | --- |
| `7A998F93` | Float | field_0 |
| `63E2CEC9` | Float | field_4 |
| `C9E0A9A4` | Float | field_8 |
| `DDE29C22` | Float | field_C |
| `D48C95F4` | Float | field_10 |
| `CEDD9529` | Float | field_14 |
| `AC2C1705` | Float | field_18 |
| `0D26D98B` | Float | field_1C |
| `6F5D8E4D` | Float | field_20 |
| `6313145D` | Float | field_24 |
| `4A83BE0B` | Float | field_28 |
| `DAE56416` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_2C |
| `2C3F4DE0` | Float | field_CC |
| `185483B6` | [List]&lt;[SLdrMaterialSoundPair](DKCTF-Ldr-Types-(D-O)#sldrmaterialsoundpair)&gt; | field_D0 |

### SLdrPlayerSlipperySurfaceSoundData
| Field | Type | Description |
| --- | --- | --- |
| `09633C8C` | Float | field_0 |
| `2A683050` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_4 |
| `A92F6A98` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_A4 |

### SLdrPlayerSound
| Field | Type | Description |
| --- | --- | --- |
| `1C7ADEB9` | Bool | field_0 |
| `326AC711` | Bool | field_1 |
| `85993698` | Bool | field_2 |

### SLdrPlayerSplineAdvancementData
| Field | Type | Description |
| --- | --- | --- |
| `9C694A55` | [SLdrPlayerMovementParameters](DKCTF-Ldr-Types-(P)#sldrplayermovementparameters) | field_0 |
| `F167ABF9` | [SLdrPlayerMovementParameters](DKCTF-Ldr-Types-(P)#sldrplayermovementparameters) | field_2C |
| `95DF952F` | Float | field_58 |
| `C2A8F2A9` | Bool | field_5C |
| `EADD6B6C` | Float | field_60 |
| `3C8F68A4` | Bool | field_64 |
| `863CF1D5` | Bool | field_65 |
| `46224E09` | Float | field_68 |
| `B0868552` | Float | field_6C |
| `AB296E96` | Float | field_70 |
| `D373D9EA` | Float | field_74 |
| `6DDB5F15` | Float | field_78 |
| `52E7D0FD` | Float | field_7C |
| `C2120004` | [SLdrPlayerSlipperySurfaceSoundData](DKCTF-Ldr-Types-(P)#sldrplayerslipperysurfacesounddata) | field_80 |
| `0C99D747` | Bool | field_1C4 |

### SLdrPlayerStalledDescentData
| Field | Type | Description |
| --- | --- | --- |
| `9298F433` | Float | field_0 |
| `4FC8D2C0` | Float | field_4 |
| `62D96F8F` | Float | field_8 |
| `D14AF202` | Float | field_C |
| `866200C4` | [String] | field_10 |
| `19B73434` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_1C |
| `2E9CC2A7` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_BC |
| `F2FB84E3` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_F0 |
| `3A342063` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_124 |

### SLdrPlayerSwimCollisionData
| Field | Type | Description |
| --- | --- | --- |
| `785C5B96` | Float | field_0 |
| `777C787B` | Float | field_4 |
| `4E5D3748` | Float | field_8 |

### SLdrPlayerSwimMovementData
| Field | Type | Description |
| --- | --- | --- |
| `8A771E7C` | Float | field_0 |
| `E2BA6240` | Float | field_4 |
| `F18C14FE` | Float | field_8 |
| `0DFEFC2B` | Float | field_C |
| `27A7374E` | Float | field_10 |
| `E4A4FDFE` | Float | field_14 |
| `CB9BC577` | Float | field_18 |
| `80B0E5A0` | Float | field_1C |
| `926EA8D8` | Float | field_20 |
| `A0A976E6` | Float | field_24 |
| `07389752` | Float | field_28 |
| `AA5B0425` | Float | field_2C |
| `CE5B9922` | Float | field_30 |
| `AE55FE76` | Float | field_34 |
| `ADE00FD2` | Float | field_38 |
| `B42E54C5` | [SLdrPlayerSwimSteeringData](DKCTF-Ldr-Types-(P)#sldrplayerswimsteeringdata) | field_3C |
| `1AF9900C` | [SLdrPlayerSwimSteeringData](DKCTF-Ldr-Types-(P)#sldrplayerswimsteeringdata) | field_4C |
| `F6CD66AA` | Float | field_5C |
| `2C0D9F4D` | Float | field_60 |

### SLdrPlayerSwimSteeringData
| Field | Type | Description |
| --- | --- | --- |
| `07B2E2AB` | Float | field_0 |
| `F1D06EA6` | Float | field_4 |
| `81C0A342` | Float | field_8 |
| `51902C3B` | Float | field_C |

### SLdrPlayerSwimSurfaceData
| Field | Type | Description |
| --- | --- | --- |
| `7747ADCE` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_0 |

### SLdrPlayerSwingData
| Field | Type | Description |
| --- | --- | --- |
| `C73B5F6A` | Float | field_0 |
| `2AE6F8F4` | Float | field_4 |
| `8FC88B48` | Float | field_8 |
| `A47D5018` | Float | field_C |
| `5BC7FEE4` | Float | field_10 |
| `79BA3E41` | Float | field_14 |
| `227D2321` | Float | field_18 |
| `998D0888` | Float | field_1C |
| `3BF0E4E9` | Float | field_20 |
| `DF4A673F` | Float | field_24 |
| `7791005E` | Float | field_28 |
| `4BBCFE5C` | Float | field_2C |
| `FAFD5EB7` | Float | field_30 |
| `50BCC6A4` | Float | field_34 |
| `C876082F` | Float | field_38 |
| `9D0190F9` | Float | field_3C |
| `75B3A202` | Float | field_40 |
| `0CB7A7DC` | Float | field_44 |
| `88936CFF` | Float | field_48 |
| `010807B4` | Float | field_4C |
| `ED77B09C` | Float | field_50 |
| `375723EC` | Float | field_54 |
| `F35FE5A9` | Float | field_58 |
| `9574C5F0` | Float | field_5C |
| `6D14AC72` | Float | field_60 |
| `94DF331E` | Float | field_64 |
| `F082C804` | Float | field_68 |
| `5C81085C` | Float | field_6C |

### SLdrPlayerTeleportData
| Field | Type | Description |
| --- | --- | --- |
| `E6F227F7` | [String] | field_0 |
| `4169E9B2` | Float | field_C |
| `492CB24D` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_10 |

### SLdrPlayerTerrainAlignmentData
| Field | Type | Description |
| --- | --- | --- |
| `16CEECAF` | Bool | field_0 |
| `6E0D14DC` | [CVector3f] | field_4 |
| `805D7AAF` | Float | field_10 |
| `110DFB35` | Float | field_14 |

### SLdrPlayerTireInteractionData
| Field | Type | Description |
| --- | --- | --- |
| `9EACA305` | Float | field_0 |
| `BA37F076` | Float | field_4 |
| `AD2AA0D7` | Float | field_8 |
| `38E1588A` | Float | field_C |

### SLdrPlayerType
| Field | Type | Description |
| --- | --- | --- |
| `DF0E4092` | [enum_10065c08](DKCTF-Ldr-Enums#enum_10065c08) | field_0 |

### SLdrPlayerZiplineData
| Field | Type | Description |
| --- | --- | --- |
| `19E4AE12` | Float | field_0 |
| `743705E7` | Float | field_4 |
| `5256D66C` | Float | field_8 |
| `A8C43A25` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_C |
| `B948C431` | [CVector3f] | field_40 |
| `70EF71ED` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_4C |
| `568E400E` | [CVector3f] | field_80 |

### SLdrPlaylist
| Field | Type | Description |
| --- | --- | --- |
| `EFD8D539` | [List]&lt;[SLdrPlaylistActions](DKCTF-Ldr-Types-(P)#sldrplaylistactions)&gt; | field_0 |

### SLdrPlaylistActions
| Field | Type | Description |
| --- | --- | --- |
| `BBA645D8` | Uint32 | field_0 |
| `DD427CDC` | [List]&lt;Int32&gt; | field_4 |

### SLdrPoiObject
| Field | Type | Description |
| --- | --- | --- |
| `0F8DE094` | Uint32 | field_0 |
| `ED96CD47` | Float | field_4 |
| `962CB720` | Bool | field_8 |
| `16B72E03` | Bool | field_9 |
| `19C5B259` | Float | field_C |
| `8E459FBB` | Float | field_10 |
| `CBF25BC5` | Bool | field_14 |
| `570E8FAC` | Bool | field_15 |

### SLdrPolarBear
| Field | Type | Description |
| --- | --- | --- |
| `20B95C9C` | [List]&lt;[Property]&gt; | field_0 |

### SLdrPolarBearActionPhase
| Field | Type | Description |
| --- | --- | --- |
| `76D88AF4` | [List]&lt;[Property]&gt; | field_0 |
| `6838A60D` | [Property] | field_C |
| `F322E014` | Uint32 | field_14 |

### SLdrPolarBearControllerData
| Field | Type | Description |
| --- | --- | --- |
| `8B9CBFC5` | Uint32 | field_0 |
| `4A30945C` | [List]&lt;[SLdrPolarBearActionPhase](DKCTF-Ldr-Types-(P)#sldrpolarbearactionphase)&gt; | field_4 |
| `B9275410` | String | field_10 |

### SLdrPolarBearCubeSling
| Field | Type | Description |
| --- | --- | --- |
| `636F00CD` | [Property] | field_0 |

### SLdrPolarBearDelayedSlam
| Field | Type | Description |
| --- | --- | --- |
| `363896AF` | [Property] | field_0 |

### SLdrPolarBearIcyCharge
| Field | Type | Description |
| --- | --- | --- |
| `1875C4D1` | [Property] | field_0 |

### SLdrPolarBearIcyRoar
| Field | Type | Description |
| --- | --- | --- |
| `B64ED435` | [Property] | field_0 |

### SLdrPolarBearMegaLeap
| Field | Type | Description |
| --- | --- | --- |
| `C73A32E2` | [Property] | field_0 |

### SLdrPolarBearMegaSlam
| Field | Type | Description |
| --- | --- | --- |
| `8C8A9D13` | [Property] | field_0 |

### SLdrPolarBearRandomAction
| Field | Type | Description |
| --- | --- | --- |
| `D7949143` | [List]&lt;[SLdrPolarBearRandomActionData](DKCTF-Ldr-Types-(P)#sldrpolarbearrandomactiondata)&gt; | field_0 |

### SLdrPolarBearRandomActionData
| Field | Type | Description |
| --- | --- | --- |
| `332AE0FF` | Uint32 | field_0 |
| `93AEFD7F` | [Property] | field_4 |

### SLdrPolarBearSlammerTime
This struct does not have any fields

### SLdrPolarBearSummersaultSlam
| Field | Type | Description |
| --- | --- | --- |
| `73C5BAB1` | [Property] | field_0 |

### SLdrPositionAtTimeSplineControl
| Field | Type | Description |
| --- | --- | --- |
| `9961F548` | [CMayaSpline] | field_0 |
| `E32F0536` | Float | field_30 |
| `3DBD4BE8` | Float | field_34 |
| `ED969F0F` | [enum_100822f8](DKCTF-Ldr-Enums#enum_100822f8) | field_38 |

### SLdrPrimaryTargetTrackingBehaviorData
This struct does not have any fields

### SLdrProductionFrontEndProxy
This struct does not have any fields

### SLdrProgressiveForceField
| Field | Type | Description |
| --- | --- | --- |
| `3B0FF045` | [CVector3f] | field_0 |
| `CE51A513` | Bool | field_C |
| `291FB57E` | [CMayaSpline] | field_10 |

### SLdrProjectedSimpleShadowReceiver
| Field | Type | Description |
| --- | --- | --- |
| `9C46993B` | Bool | field_0 |
| `AAAFAEE5` | Bool | field_1 |
| `4B9F03C7` | [CObjectId] | field_4 |
| `D371B0C2` | [SLdrDepthBiasOverride](DKCTF-Ldr-Types-(D-O)#sldrdepthbiasoverride) | field_14 |

### SLdrProjectile
| Field | Type | Description |
| --- | --- | --- |
| `1D2CAA5B` | [SLdrProjectileLaunchData](DKCTF-Ldr-Types-(P)#sldrprojectilelaunchdata) | field_0 |
| `24D128E9` | [SLdrProjectileLifetimeData](DKCTF-Ldr-Types-(P)#sldrprojectilelifetimedata) | field_3C |
| `1477F1F0` | [SLdrProjectileCollisionData](DKCTF-Ldr-Types-(P)#sldrprojectilecollisiondata) | field_E8 |
| `FBB4AC81` | Bool | field_18C |
| `742A18E9` | Bool | field_18D |

### SLdrProjectileAttackActionFireProjectile
| Field | Type | Description |
| --- | --- | --- |
| `215C83DE` | Uint32 | field_0 |

### SLdrProjectileAttackActionPause
| Field | Type | Description |
| --- | --- | --- |
| `AA6FD324` | Float | field_0 |

### SLdrProjectileAttackActionSequence
| Field | Type | Description |
| --- | --- | --- |
| `CC01A3D5` | [List]&lt;[Property]&gt; | field_0 |

### SLdrProjectileAttackActionSequenceRandom
| Field | Type | Description |
| --- | --- | --- |
| `863E1A6A` | [List]&lt;[Property]&gt; | field_0 |

### SLdrProjectileAttackWeightedAction
| Field | Type | Description |
| --- | --- | --- |
| `C88EBEF5` | Float | field_0 |
| `8D32B2D5` | [Property] | field_4 |

### SLdrProjectileBounceData
| Field | Type | Description |
| --- | --- | --- |
| `5B6FCB7F` | Uint32 | field_0 |
| `2446D920` | Float | field_4 |
| `77871F50` | Float | field_8 |
| `94EF4630` | Float | field_C |
| `A1859146` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_10 |
| `B8AE2BC2` | Bool | field_44 |
| `5980032E` | [CVector3f] | field_48 |
| `69FD9016` | [enum_10072584](DKCTF-Ldr-Enums#enum_10072584) | field_54 |
| `EF5BF2DA` | Bool | field_58 |
| `30AAE17C` | Bool | field_59 |
| `EB7C7CC2` | Bool | field_5A |

### SLdrProjectileCollisionData
| Field | Type | Description |
| --- | --- | --- |
| `38269260` | [Property] | field_0 |
| `484976DE` | Bool | field_8 |
| `1D3A2A0D` | Bool | field_9 |
| `11232AFB` | Bool | field_A |
| `E0FF6220` | Bool | field_B |
| `B1330D9E` | Bool | field_C |
| `70A56AC8` | [SLdrProjectileBounceData](DKCTF-Ldr-Types-(P)#sldrprojectilebouncedata) | field_10 |
| `52B27FD1` | [List]&lt;[SLdrProjectileCollisionResponseData](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionresponsedata)&gt; | field_6C |
| `46735B04` | [SLdrDamageInfo](DKCTF-Ldr-Types-(D-O)#sldrdamageinfo) | field_78 |
| `BA37938E` | Bool | field_9C |
| `94EA9C9F` | Float | field_A0 |

### SLdrProjectileCollisionIgnoreFlags
| Field | Type | Description |
| --- | --- | --- |
| `3F7BF6BA` | Bool | field_0 |
| `62CEEBB0` | Bool | field_1 |
| `04A16BC8` | Bool | field_2 |
| `DC9AB8F2` | Bool | field_3 |
| `26DDA71E` | Bool | field_4 |
| `CC160DEB` | Bool | field_5 |
| `61C9FDDD` | Bool | field_6 |
| `1C8EFD05` | Bool | field_7 |
| `66350B50` | Bool | field_8 |

### SLdrProjectileCollisionPrimitiveAABox
| Field | Type | Description |
| --- | --- | --- |
| `A00EC692` | [Property] | field_0 |
| `C51CB4FA` | [SLdrProjectileCollisionPrimitiveIgnoreFlags](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionprimitiveignoreflags) | field_8 |

### SLdrProjectileCollisionPrimitiveIgnoreFlags
| Field | Type | Description |
| --- | --- | --- |
| `27A03E2C` | [SLdrProjectileCollisionIgnoreFlags](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionignoreflags) | field_0 |
| `C688B1DF` | [SLdrProjectileCollisionIgnoreFlags](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionignoreflags) | field_9 |
| `F7AC4EF9` | Bool | field_12 |

### SLdrProjectileCollisionPrimitiveModelBounds
| Field | Type | Description |
| --- | --- | --- |
| `775405EF` | [SLdrProjectileCollisionPrimitiveIgnoreFlags](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionprimitiveignoreflags) | field_0 |

### SLdrProjectileCollisionPrimitiveSphere
| Field | Type | Description |
| --- | --- | --- |
| `61B40DFA` | [Property] | field_0 |
| `4F5E1EFB` | [SLdrProjectileCollisionPrimitiveIgnoreFlags](DKCTF-Ldr-Types-(P)#sldrprojectilecollisionprimitiveignoreflags) | field_8 |

### SLdrProjectileCollisionResponseData
| Field | Type | Description |
| --- | --- | --- |
| `5BB37C51` | [enum_100725bc](DKCTF-Ldr-Enums#enum_100725bc) | field_0 |
| `3441AA04` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_4 |
| `95507586` | Bool | field_38 |

### SLdrProjectileColorFadeData
| Field | Type | Description |
| --- | --- | --- |
| `F033D30B` | Float | field_0 |
| `68A9BF83` | Float | field_4 |
| `E4BC4AFF` | [CColor4f] | field_8 |
| `ADAB1DCB` | [CColor4f] | field_18 |
| `294DC894` | [CColor4f] | field_28 |
| `EA8B8272` | Bool | field_38 |
| `7AE7A309` | Bool | field_39 |
| `1A622474` | Bool | field_3A |

### SLdrProjectileEffectData
| Field | Type | Description |
| --- | --- | --- |
| `BE31CAF2` | [CObjectId] | field_0 |
| `23FC48AA` | Bool | field_10 |

### SLdrProjectileLaunchData
| Field | Type | Description |
| --- | --- | --- |
| `8539AEE1` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_0 |
| `8A2161C5` | [Property] | field_34 |

### SLdrProjectileLifetimeData
| Field | Type | Description |
| --- | --- | --- |
| `B68FDB8D` | Float | field_0 |
| `78CE6E99` | Float | field_4 |
| `B00114F7` | Bool | field_8 |
| `14E5CF51` | [List]&lt;[SLdrProjectileEffectData](DKCTF-Ldr-Types-(P)#sldrprojectileeffectdata)&gt; | field_C |
| `9D8442DC` | [CObjectId] | field_18 |
| `D78CAB39` | [enum_100725f8](DKCTF-Ldr-Enums#enum_100725f8) | field_28 |
| `EBEF249B` | Bool | field_2C |
| `A9785D5B` | [CVector3f] | field_30 |
| `F3DFB351` | [CVector3f] | field_3C |
| `ACB838A6` | [CVector3f] | field_48 |
| `22E850BA` | Bool | field_54 |
| `CB573F46` | [SLdrProjectileColorFadeData](DKCTF-Ldr-Types-(P)#sldrprojectilecolorfadedata) | field_58 |
| `DB030318` | Float | field_94 |
| `F799D5CD` | [CVector3f] | field_98 |
| `F1C70234` | [Property] | field_A4 |

### SLdrProjectileMotionHomingMissile
| Field | Type | Description |
| --- | --- | --- |
| `94439F7F` | [enum_1008169c](DKCTF-Ldr-Enums#enum_1008169c) | field_0 |
| `F17C6DCB` | Float | field_4 |
| `2DFA8465` | [CMayaSpline] | field_8 |

### SLdrProjectileMotionPhysics
| Field | Type | Description |
| --- | --- | --- |
| `6CFCAA93` | [enum_100817d8](DKCTF-Ldr-Enums#enum_100817d8) | field_0 |
| `36288388` | [enum_10081788](DKCTF-Ldr-Enums#enum_10081788) | field_4 |
| `6134BDF7` | [CVector3f] | field_8 |
| `513AB727` | [CVector3f] | field_14 |
| `B83C3432` | Float | field_20 |
| `9B24DA44` | Float | field_24 |
| `0348D3A0` | Float | field_28 |
| `1160B1F2` | Float | field_2C |
| `793C77EE` | Float | field_30 |
| `BB70337F` | [enum_10072584](DKCTF-Ldr-Enums#enum_10072584) | field_34 |
| `B77B5FC0` | Bool | field_38 |
| `E4F59846` | Float | field_3C |
| `15096C1F` | Bool | field_40 |

### SLdrProjectileMotionSpline
| Field | Type | Description |
| --- | --- | --- |
| `41EF4565` | [CMayaSpline] | field_0 |
| `8CC8DA65` | [CMayaSpline] | field_30 |
| `CCD1E5D0` | [CMayaSpline] | field_60 |

### SLdrProjectileMotionTargetedPhysics
| Field | Type | Description |
| --- | --- | --- |
| `CF20F779` | [enum_100819cc](DKCTF-Ldr-Enums#enum_100819cc) | field_0 |
| `1E311363` | Float | field_4 |
| `E804CC34` | [enum_100819fc](DKCTF-Ldr-Enums#enum_100819fc) | field_8 |
| `4EC84D1B` | Float | field_C |
| `728C37F7` | Float | field_10 |
| `9F2CCA1C` | Float | field_14 |
| `38FF2038` | Float | field_18 |
| `ADCF33BA` | Bool | field_1C |
| `47782505` | Bool | field_1D |
| `FCB2F7E3` | Float | field_20 |
| `9CC408C6` | Float | field_24 |
| `44DF472D` | Bool | field_28 |
| `27EF6261` | Float | field_2C |
| `66EA0819` | Float | field_30 |
| `0D085E38` | Bool | field_34 |
| `9E349EAE` | Bool | field_35 |
| `6C50FD67` | Bool | field_36 |
| `6C6ABC25` | Float | field_38 |
| `6FFF2FB4` | Float | field_3C |
| `4A41121B` | Bool | field_40 |
| `DD59E501` | Float | field_44 |
| `4F67BAEE` | [SLdrCollisionFilters](DKCTF-Ldr-Types-(A-C)#sldrcollisionfilters) | field_48 |

### SLdrProjectileMotionTargetedSpline
| Field | Type | Description |
| --- | --- | --- |
| `2F61C44B` | [enum_10081b18](DKCTF-Ldr-Enums#enum_10081b18) | field_0 |
| `695FA98E` | Float | field_4 |
| `70F742FB` | Float | field_8 |
| `20A365A5` | [CMayaSpline] | field_C |
| `EF309C61` | [CMayaSpline] | field_3C |
| `2269C05D` | Bool | field_6C |
| `89B8B5C3` | Bool | field_6D |

### SLdrProjectileMotionTerrainMovement
| Field | Type | Description |
| --- | --- | --- |
| `2D71AF6A` | Float | field_0 |
| `E3A6E3EB` | Bool | field_4 |
| `F8AD1108` | Bool | field_5 |
| `9FE8F876` | Bool | field_6 |
| `44BB6327` | Bool | field_7 |
| `C71A19EA` | [SLdrTerrainAlignment](DKCTF-Ldr-Types-(Q-Z)#sldrterrainalignment) | field_8 |

### SLdrProjectileMotionWaterCurrent
This struct does not have any fields

### SLdrProjectileMotionWaypointFollower
| Field | Type | Description |
| --- | --- | --- |
| `5574738F` | [enum_1005b060](DKCTF-Ldr-Enums#enum_1005b060) | field_0 |
| `AC9A023C` | [CMayaSpline] | field_4 |

### SLdrProportionalConvergenceData
| Field | Type | Description |
| --- | --- | --- |
| `1762266E` | Float | field_0 |
| `172BC391` | [CMayaSpline] | field_4 |

### SLdrPufferFish
| Field | Type | Description |
| --- | --- | --- |
| `8D31A9C7` | [List]&lt;[Property]&gt; | field_0 |

### SLdrPufferFishActionPhase
| Field | Type | Description |
| --- | --- | --- |
| `07E4BF3E` | [List]&lt;[Property]&gt; | field_0 |
| `A79AA77B` | [Property] | field_C |
| `DBE3BF32` | Uint32 | field_14 |

### SLdrPufferFishBounceAnimDriven
| Field | Type | Description |
| --- | --- | --- |
| `45B4E2AE` | [enum_100747f0](DKCTF-Ldr-Enums#enum_100747f0) | field_0 |
| `9D1D788F` | Uint32 | field_4 |
| `1170FE25` | Uint32 | field_8 |
| `9E784758` | [enum_10074818](DKCTF-Ldr-Enums#enum_10074818) | field_C |

### SLdrPufferFishBounceSeekPlayer
| Field | Type | Description |
| --- | --- | --- |
| `ECC79EB3` | [enum_10074818](DKCTF-Ldr-Enums#enum_10074818) | field_0 |
| `87EA3B2E` | Float | field_4 |
| `59B10F76` | Float | field_8 |
| `8D67290C` | Float | field_C |
| `5F6AE3E1` | Float | field_10 |
| `68BAE6D0` | Float | field_14 |
| `6313EB30` | Float | field_18 |

### SLdrPufferFishControllerData
| Field | Type | Description |
| --- | --- | --- |
| `9453C6C6` | [enum_10074818](DKCTF-Ldr-Enums#enum_10074818) | field_0 |
| `A6725D64` | Uint32 | field_4 |
| `2B1415A4` | [List]&lt;[SLdrPufferFishActionPhase](DKCTF-Ldr-Types-(P)#sldrpufferfishactionphase)&gt; | field_8 |
| `77FBF6B4` | Float | field_14 |
| `C845A0BD` | [Property] | field_18 |
| `36155D63` | [Property] | field_20 |
| `17C2ADAD` | [Property] | field_28 |
| `8C8775DE` | [Property] | field_30 |
| `EC69FEF6` | [String] | field_38 |
| `C60485DB` | Float | field_44 |
| `0F5DAD9B` | [Property] | field_48 |
| `74851552` | String | field_50 |

### SLdrPufferFishExhale
| Field | Type | Description |
| --- | --- | --- |
| `61C9492B` | [enum_10074a70](DKCTF-Ldr-Enums#enum_10074a70) | field_0 |

### SLdrPufferFishInhale
This struct does not have any fields

### SLdrPufferFishMegaRoll
| Field | Type | Description |
| --- | --- | --- |
| `C94E3447` | Float | field_0 |
| `2B6A0FE6` | Float | field_4 |

### SLdrPufferFishSpitObjects
| Field | Type | Description |
| --- | --- | --- |
| `82CB28D9` | Bool | field_0 |
| `361244F1` | Float | field_4 |
| `FFA16B66` | Float | field_8 |
| `24A40313` | NPufferFishPasDefs::EGeneratedObjectType | field_C |
| `85DC373D` | Float | field_18 |
| `F551598A` | Float | field_1C |
| `5F60040A` | Float | field_20 |
| `2DF0D69F` | [enum_10074dbc](DKCTF-Ldr-Enums#enum_10074dbc) | field_24 |
| `151BC4F2` | [enum_10074a70](DKCTF-Ldr-Enums#enum_10074a70) | field_28 |

### SLdrPufferFishSwimCharge
| Field | Type | Description |
| --- | --- | --- |
| `A3A9498A` | Uint32 | field_0 |
| `08436A98` | Float | field_4 |
| `F2AF7565` | Float | field_8 |
| `38B9A4B9` | Float | field_C |
| `3717C8A2` | Float | field_10 |
| `FF3D6777` | [SLdrKnockbackProceduralData](DKCTF-Ldr-Types-(D-O)#sldrknockbackproceduraldata) | field_14 |
| `197A33A3` | Float | field_20 |
| `E82009D7` | Uint32 | field_24 |
| `5775882D` | [Property] | field_28 |
| `AC002264` | Float | field_30 |
| `7BBDB17E` | Bool | field_34 |
| `CADF6CF4` | Float | field_38 |
| `7CC068EC` | Float | field_3C |
| `F16AD44A` | Float | field_40 |
| `6BA0301D` | Float | field_44 |

### SLdrPufferFishSwimSeekPlayer
| Field | Type | Description |
| --- | --- | --- |
| `534C3C11` | Float | field_0 |
| `D29C6BF4` | [enum_10074818](DKCTF-Ldr-Enums#enum_10074818) | field_4 |
| `A0982672` | Float | field_8 |

### SLdrPufferFishWallSlam
| Field | Type | Description |
| --- | --- | --- |
| `A17C013C` | Uint32 | field_0 |

### SLdrPullbackMotionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `FD3159E6` | Float | field_0 |
| `72ABAF72` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_4 |

[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[CAABox]: DKCTF-Types#caabox
[CVector3f]: DKCTF-Types#cvector3f
[CColor4f]: DKCTF-Types#ccolor4f
[CMayaSpline]: DKCTF-Types#cmayaspline
[CTimelineData]: DKCTF-Types#ctimelinedata
[Property]: #property-format
[List]: DKCTF-Types#list
[String]: DKCTF-Types#string
[CString]: DKCTF-Types#cstring