This page documents the ldr structs whose name starts with A-C. See [[DKCTF Ldr Types]] for more information about ldr structs.

### SLdrRambiControllerData
| Field | Type | Description |
| --- | --- | --- |
| `6F4B4A83` | Float | field_0 |
| `08212A3C` | Float | field_4 |
| `FDA2638E` | Float | field_8 |
| `90B20241` | Float | field_C |
| `0948E616` | Float | field_10 |
| `95B33485` | Float | field_14 |

### SLdrRambiCrate
| Field | Type | Description |
| --- | --- | --- |
| `AAB7F099` | [CObjectId] | field_0 |
| `BE20747E` | [String] | field_10 |
| `0CE52E90` | [String] | field_1C |
| `3E3291D1` | Float | field_28 |
| `D84C61C0` | Float | field_2C |
| `1615D964` | Float | field_30 |
| `BF341699` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_34 |

### SLdrRandomBopJumpSequence
| Field | Type | Description |
| --- | --- | --- |
| `1E5AC262` | [List]&lt;[SLdrBopJumpProceduralJumpData](DKCTF-Ldr-Types-(A-C)#sldrbopjumpproceduraljumpdata)&gt; | field_0 |

### SLdrRectangle
| Field | Type | Description |
| --- | --- | --- |
| `5794204E` | Float | field_0 |
| `72103D5E` | Float | field_4 |

### SLdrRelay
| Field | Type | Description |
| --- | --- | --- |
| `F59484E6` | Bool | field_0 |
| `49D81978` | Bool | field_1 |

### SLdrRelayAutoFire
This struct does not have any fields

### SLdrRelayConditional
| Field | Type | Description |
| --- | --- | --- |
| `3FFE7883` | Bool | field_0 |
| `C2E39C54` | [SLdrRelayConditionalTest](DKCTF-Ldr-Types-(Q-Z)#sldrrelayconditionaltest) | field_4 |
| `052EB2FA` | [SLdrRelayConditionalTest](DKCTF-Ldr-Types-(Q-Z)#sldrrelayconditionaltest) | field_1C |
| `2292940A` | [SLdrRelayConditionalTest](DKCTF-Ldr-Types-(Q-Z)#sldrrelayconditionaltest) | field_34 |
| `67249679` | [SLdrRelayConditionalTest](DKCTF-Ldr-Types-(Q-Z)#sldrrelayconditionaltest) | field_4C |

### SLdrRelayConditionalTest
| Field | Type | Description |
| --- | --- | --- |
| `07DBAD20` | [enum_1006d010](DKCTF-Ldr-Enums#enum_1006d010) | field_0 |
| `D3802722` | [enum_1006d028](DKCTF-Ldr-Enums#enum_1006d028) | field_4 |
| `4F8C21DE` | [enum_1006d060](DKCTF-Ldr-Enums#enum_1006d060) | field_8 |
| `02C55115` | [enum_1006d028](DKCTF-Ldr-Enums#enum_1006d028) | field_C |
| `F1D4D4B4` | [SLdrPlayerItem](DKCTF-Ldr-Types-(P)#sldrplayeritem) | field_10 |
| `47C63B1D` | Uint32 | field_14 |

### SLdrRelayProbabilityGameMode
| Field | Type | Description |
| --- | --- | --- |
| `5F595FE7` | [SLdrRelayProbabilityGameModeData](DKCTF-Ldr-Types-(Q-Z)#sldrrelayprobabilitygamemodedata) | field_0 |
| `2FBAC003` | [SLdrRelayProbabilityGameModeData](DKCTF-Ldr-Types-(Q-Z)#sldrrelayprobabilitygamemodedata) | field_28 |
| `1F8ADB0E` | [SLdrRelayProbabilityGameModeData](DKCTF-Ldr-Types-(Q-Z)#sldrrelayprobabilitygamemodedata) | field_50 |
| `7F316A52` | [SLdrRelayProbabilityGameModeData](DKCTF-Ldr-Types-(Q-Z)#sldrrelayprobabilitygamemodedata) | field_78 |

### SLdrRelayProbabilityGameModeData
| Field | Type | Description |
| --- | --- | --- |
| `C78402D5` | Float | field_0 |
| `2A20B180` | Float | field_4 |
| `6E386824` | Float | field_8 |
| `A4198C41` | Float | field_C |
| `58DF2013` | Float | field_10 |
| `A7E440E4` | Float | field_14 |
| `0D793710` | Float | field_18 |
| `D4DEE41E` | Float | field_1C |
| `84BB91F2` | Float | field_20 |
| `63F6DAC4` | Float | field_24 |

### SLdrRelayRandom
| Field | Type | Description |
| --- | --- | --- |
| `2BE9FABC` | Bool | field_0 |
| `95934127` | Bool | field_1 |
| `A4C065DB` | Uint32 | field_4 |
| `2FB6BB5E` | Uint32 | field_8 |
| `E43DAE98` | Uint32 | field_C |
| `C5DAB447` | Uint32 | field_10 |
| `9C327FDF` | Uint32 | field_14 |
| `05C8FABA` | Bool | field_18 |

### SLdrReloadSetLoader
| Field | Type | Description |
| --- | --- | --- |
| `1BC676D9` | [List]&lt;[CGuid]&gt; | field_0 |

### SLdrRender
| Field | Type | Description |
| --- | --- | --- |
| `948D7F67` | [Property] | field_0 |
| `2B1317A0` | [SLdrModelLightingData](DKCTF-Ldr-Types-(D-O)#sldrmodellightingdata) | field_8 |

### SLdrRenderAnimatedModel
| Field | Type | Description |
| --- | --- | --- |
| `6CD6726A` | [CObjectId] | field_0 |
| `362CA84B` | [String] | field_10 |
| `4C296D10` | Float | field_1C |
| `1B0B9230` | Float | field_20 |
| `A7B66D7A` | Bool | field_24 |
| `C60D7BB7` | Bool | field_25 |
| `18B6EBF7` | Bool | field_26 |
| `0EA96E02` | Bool | field_27 |
| `61D31DA5` | Bool | field_28 |
| `B5BFCDE3` | Float | field_2C |
| `DAF36550` | [List]&lt;[SLdrMaterialDataOverride](DKCTF-Ldr-Types-(D-O)#sldrmaterialdataoverride)&gt; | field_30 |
| `D291C1DD` | [SLdrDepthBiasOverride](DKCTF-Ldr-Types-(D-O)#sldrdepthbiasoverride) | field_3C |
| `AA18B454` | [SLdrRenderAnimatedModelFlags](DKCTF-Ldr-Types-(Q-Z)#sldrrenderanimatedmodelflags) | field_40 |
| `DE27DFA4` | [SLdrRenderAnimatedModelSort](DKCTF-Ldr-Types-(Q-Z)#sldrrenderanimatedmodelsort) | field_44 |
| `1B69D5ED` | Bool | field_4C |

### SLdrRenderAnimatedModelFlags
| Field | Type | Description |
| --- | --- | --- |
| `3FC1BA75` | Bool | field_0 |
| `B8587959` | Bool | field_1 |

### SLdrRenderAnimatedModelSort
| Field | Type | Description |
| --- | --- | --- |
| `2511DBBB` | [enum_100179c4](DKCTF-Ldr-Enums#enum_100179c4) | field_0 |
| `E315AEBA` | Float | field_4 |

### SLdrRenderGroup
| Field | Type | Description |
| --- | --- | --- |
| `CA976DC7` | [enum_1006d580](DKCTF-Ldr-Enums#enum_1006d580) | field_0 |

### SLdrRenderMethodGameMode
| Field | Type | Description |
| --- | --- | --- |
| `6F3201B9` | [Property] | field_0 |
| `1B53F39E` | [Property] | field_8 |

### SLdrRenderMethodResolver
This struct does not have any fields

### SLdrRenderStaticModel
| Field | Type | Description |
| --- | --- | --- |
| `E8BDC12B` | [CObjectId] | field_0 |
| `FE69F600` | [List]&lt;[SLdrMaterialDataOverride](DKCTF-Ldr-Types-(D-O)#sldrmaterialdataoverride)&gt; | field_10 |
| `BA315753` | [SLdrDepthBiasOverride](DKCTF-Ldr-Types-(D-O)#sldrdepthbiasoverride) | field_1C |
| `C88CFE7C` | [SLdrRenderStaticModelFlags](DKCTF-Ldr-Types-(Q-Z)#sldrrenderstaticmodelflags) | field_20 |
| `7721158B` | [SLdrRenderStaticModelSort](DKCTF-Ldr-Types-(Q-Z)#sldrrenderstaticmodelsort) | field_28 |

### SLdrRenderStaticModelArray
| Field | Type | Description |
| --- | --- | --- |
| `E2517798` | [List]&lt;[CObjectId]&gt; | field_0 |
| `B885CF8C` | [List]&lt;[SLdrMaterialDataOverride](DKCTF-Ldr-Types-(D-O)#sldrmaterialdataoverride)&gt; | field_C |
| `233ABDFB` | [SLdrDepthBiasOverride](DKCTF-Ldr-Types-(D-O)#sldrdepthbiasoverride) | field_18 |

### SLdrRenderStaticModelFlags
| Field | Type | Description |
| --- | --- | --- |
| `903A5083` | Bool | field_0 |
| `077F0C20` | Bool | field_1 |
| `5002B79B` | Bool | field_2 |
| `890498CC` | Bool | field_3 |
| `8A444676` | Bool | field_4 |

### SLdrRenderStaticModelSort
| Field | Type | Description |
| --- | --- | --- |
| `E3E7FFC0` | [enum_100179c4](DKCTF-Ldr-Enums#enum_100179c4) | field_0 |
| `9F0195E0` | Float | field_4 |

### SLdrRenderToFlash
| Field | Type | Description |
| --- | --- | --- |
| `51576F2B` | [enum_1006d728](DKCTF-Ldr-Enums#enum_1006d728) | field_0 |
| `29BC1438` | [enum_1006d720](DKCTF-Ldr-Enums#enum_1006d720) | field_4 |

### SLdrRenderWorld
| Field | Type | Description |
| --- | --- | --- |
| `9339AFEE` | [CObjectId] | field_0 |
| `1A3BC4DB` | [SLdrModelLightingData](DKCTF-Ldr-Types-(D-O)#sldrmodellightingdata) | field_10 |
| `A1DCE201` | [SLdrRenderWorldFlags](DKCTF-Ldr-Types-(Q-Z)#sldrrenderworldflags) | field_2C |

### SLdrRenderWorldFlags
| Field | Type | Description |
| --- | --- | --- |
| `EDB6D296` | Bool | field_0 |
| `7602A14A` | Bool | field_1 |

### SLdrResetDetectionCameraBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `D8BE6FE1` | Bool | field_0 |
| `A3F69626` | Bool | field_1 |
| `CC6C7350` | Float | field_4 |

### SLdrRespawn
| Field | Type | Description |
| --- | --- | --- |
| `B99A9FA4` | Bool | field_0 |
| `207FA632` | [Property] | field_4 |
| `2B213D1A` | Bool | field_C |
| `D4B2A1BE` | Bool | field_D |
| `54258A09` | Bool | field_E |
| `4CC6B5B4` | Float | field_10 |
| `3D644414` | Float | field_14 |
| `066FD586` | [enum_1006dbd0](DKCTF-Ldr-Enums#enum_1006dbd0) | field_18 |
| `D06121AF` | Bool | field_1C |
| `5392E41B` | Bool | field_1D |
| `EE2F13BD` | Float | field_20 |
| `EF02F369` | Float | field_24 |
| `63DA8221` | Bool | field_28 |
| `037C2133` | Bool | field_29 |
| `9563630B` | Bool | field_2A |
| `CFA2BF79` | Float | field_2C |
| `A4312C51` | Float | field_30 |
| `3F867032` | Float | field_34 |
| `832E3481` | Float | field_38 |
| `A8209738` | Bool | field_3C |
| `B2BD0E78` | Bool | field_3D |
| `4224CBE6` | Bool | field_3E |
| `53B35E6C` | Float | field_40 |
| `C80BBEEC` | Float | field_44 |
| `46E5A833` | Bool | field_48 |

### SLdrRespawnBalloon
| Field | Type | Description |
| --- | --- | --- |
| `07431838` | Float | field_0 |
| `B07FBDED` | Float | field_4 |
| `9D24B4D8` | [String] | field_8 |
| `2B69E419` | Float | field_14 |
| `C73D1C4E` | Float | field_18 |
| `2F247DEB` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_1C |
| `3FB0AA91` | [SLdrExplosionData](DKCTF-Ldr-Types-(D-O)#sldrexplosiondata) | field_50 |

### SLdrRestrictPositionCameraBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `7075DE92` | [Property] | field_0 |
| `6B492AF0` | Bool | field_8 |
| `34E3D2F8` | Bool | field_9 |
| `E228EE5F` | Bool | field_A |
| `AC27FDB8` | Bool | field_B |

### SLdrRetronome
| Field | Type | Description |
| --- | --- | --- |
| `63162A7B` | Float | field_0 |
| `5AA73F8C` | Bool | field_4 |
| `8C75C29E` | Bool | field_5 |
| `8802E5C5` | Bool | field_6 |
| `B574F8CE` | Bool | field_7 |

### SLdrRetronomeDriver
| Field | Type | Description |
| --- | --- | --- |
| `E8D470BE` | Uint32 | field_0 |
| `FBA49457` | Uint32 | field_4 |
| `D10CD5AA` | Float | field_8 |
| `7F5566F8` | Float | field_C |
| `C566A747` | Bool | field_10 |
| `F45E20CD` | [List]&lt;Int32&gt; | field_14 |

### SLdrReverbSettings
| Field | Type | Description |
| --- | --- | --- |
| `813126BA` | Uint32 | field_0 |
| `F4F87597` | Float | field_4 |
| `6A21E4B1` | [CMayaSpline] | field_8 |
| `3264BB66` | Float | field_38 |
| `11B84DFF` | [CMayaSpline] | field_3C |
| `304DCB27` | Float | field_6C |
| `1EC9752A` | [CMayaSpline] | field_70 |
| `34185C9A` | Float | field_A0 |
| `FACD2945` | [CMayaSpline] | field_A4 |
| `B1DB5376` | Float | field_D4 |
| `764BDE84` | [CMayaSpline] | field_D8 |
| `54882C23` | Float | field_108 |
| `A296D988` | [CMayaSpline] | field_10C |

### SLdrRocketBarrelProxy
| Field | Type | Description |
| --- | --- | --- |
| `36A93DD3` | [SLdrPlayerCharactersBitField](DKCTF-Ldr-Types-(P)#sldrplayercharactersbitfield) | field_0 |
| `92476CA1` | Float | field_8 |
| `35FFA1C2` | Float | field_C |
| `7400297A` | Float | field_10 |
| `B9630FC3` | Float | field_14 |
| `9655D783` | Float | field_18 |

### SLdrRocketBarrelThrustData
| Field | Type | Description |
| --- | --- | --- |
| `1A3F304A` | Float | field_0 |
| `7E5A06A3` | Float | field_4 |
| `D63BD570` | Float | field_8 |
| `E376F502` | Float | field_C |
| `59B5178A` | Float | field_10 |
| `191C3870` | Float | field_14 |
| `6BA67A9D` | Float | field_18 |
| `BF6F7CED` | Float | field_1C |
| `4294960C` | Float | field_20 |
| `81AC6934` | Float | field_24 |
| `757AA6FC` | Float | field_28 |
| `17E3F385` | Float | field_2C |
| `15E54E4F` | Float | field_30 |
| `62A3FB4B` | Float | field_34 |
| `BFD14946` | Float | field_38 |
| `C1EAA39E` | Float | field_3C |
| `C938C76D` | Float | field_40 |
| `1EBAAEC7` | Float | field_44 |
| `EBB70FFC` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_48 |
| `310B4B8F` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_E8 |
| `45796195` | Float | field_188 |
| `39B77E37` | Float | field_18C |
| `15AEC0E1` | Float | field_190 |
| `A0EDE271` | Float | field_194 |
| `EC152845` | Float | field_198 |
| `F5C3C2D2` | Float | field_19C |
| `BE89FEA3` | Float | field_1A0 |
| `33B4AD30` | Float | field_1A4 |

### SLdrRocketBarrelWakeData
| Field | Type | Description |
| --- | --- | --- |
| `4989F035` | Float | field_0 |
| `A62736CB` | Float | field_4 |
| `AF890BE4` | Float | field_8 |
| `E3E0F3C0` | Float | field_C |
| `4E0AB475` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_10 |

### SLdrRoomRenderSettings
| Field | Type | Description |
| --- | --- | --- |
| `8C6C2969` | Bool | field_0 |
| `52D6E77C` | Bool | field_1 |
| `71A12A41` | Bool | field_2 |
| `E95BE09F` | Bool | field_3 |
| `92184C73` | [CColor4f] | field_4 |

### SLdrRoomSettings
| Field | Type | Description |
| --- | --- | --- |
| `C028D01F` | [SLdrRoomRenderSettings](DKCTF-Ldr-Types-(Q-Z)#sldrroomrendersettings) | field_0 |

### SLdrRuleSetData
| Field | Type | Description |
| --- | --- | --- |
| `FC22AD62` | [List]&lt;[CObjectId]&gt; | field_0 |

### SLdrRumbleEffect
| Field | Type | Description |
| --- | --- | --- |
| `1D943EC1` | Bool | field_0 |
| `E9B0D183` | Bool | field_1 |
| `C65A2B54` | Bool | field_2 |
| `A163C2EA` | Bool | field_3 |
| `F15C12C0` | Bool | field_4 |
| `B85A10CF` | Bool | field_5 |
| `3F98B46B` | Bool | field_6 |
| `62EC77C4` | Bool | field_7 |
| `ED372C0A` | [CMayaSpline] | field_8 |
| `90247CDE` | Float | field_38 |
| `B2396176` | [enum_1006e734](DKCTF-Ldr-Enums#enum_1006e734) | field_3C |

### SLdrScaleSplineControl
| Field | Type | Description |
| --- | --- | --- |
| `6D527A9F` | [CMayaSpline] | field_0 |
| `D7A45EDB` | [CMayaSpline] | field_30 |
| `5865942B` | [CMayaSpline] | field_60 |

### SLdrScreenCaptureToFlash
| Field | Type | Description |
| --- | --- | --- |
| `F5DD3E20` | [enum_1006e8e0](DKCTF-Ldr-Enums#enum_1006e8e0) | field_0 |

### SLdrSeaLion
| Field | Type | Description |
| --- | --- | --- |
| `4A528612` | [List]&lt;[Property]&gt; | field_0 |

### SLdrSeaLionAttackPhase
| Field | Type | Description |
| --- | --- | --- |
| `EFDD0056` | Float | field_0 |
| `4F29FA45` | Bool | field_4 |
| `02B8D3F9` | [SLdrSeaLionBoppedActionList](DKCTF-Ldr-Types-(Q-Z)#sldrsealionboppedactionlist) | field_8 |
| `7D57CB3F` | [List]&lt;[Property]&gt; | field_1C |
| `772229D4` | [Property] | field_28 |

### SLdrSeaLionBellyFlop
| Field | Type | Description |
| --- | --- | --- |
| `0D5AB338` | Uint32 | field_0 |
| `0CF79AF5` | Uint32 | field_4 |

### SLdrSeaLionBoppedActionList
| Field | Type | Description |
| --- | --- | --- |
| `F1C30A31` | [List]&lt;[Property]&gt; | field_0 |
| `94E809CB` | Uint32 | field_C |
| `C05B988A` | Uint32 | field_10 |

### SLdrSeaLionBreach
| Field | Type | Description |
| --- | --- | --- |
| `6B5E8683` | Float | field_0 |
| `5F63CF91` | [List]&lt;[SLdrSeaLionBreachData](DKCTF-Ldr-Types-(Q-Z)#sldrsealionbreachdata)&gt; | field_4 |
| `F19D5A95` | Uint32 | field_10 |
| `6F4B4CAF` | Uint32 | field_14 |
| `0E30EAB5` | Float | field_18 |
| `B4134B0B` | Float | field_1C |

### SLdrSeaLionBreachData
| Field | Type | Description |
| --- | --- | --- |
| `49F482A9` | Uint32 | field_0 |
| `BDA1258F` | Uint32 | field_4 |
| `C794046F` | Float | field_8 |
| `E89C0F37` | Float | field_C |

### SLdrSeaLionControllerData
| Field | Type | Description |
| --- | --- | --- |
| `3F29FCF3` | String | field_0 |
| `818AB0AF` | [List]&lt;[SLdrSeaLionAttackPhase](DKCTF-Ldr-Types-(Q-Z)#sldrsealionattackphase)&gt; | field_C |

### SLdrSeaLionHandStand
| Field | Type | Description |
| --- | --- | --- |
| `3D782185` | Bool | field_0 |

### SLdrSeaLionLowRoller
| Field | Type | Description |
| --- | --- | --- |
| `57061E78` | Uint32 | field_0 |
| `B2777B0B` | Uint32 | field_4 |

### SLdrSeaLionRuleSetData
This struct does not have any fields

### SLdrSeaLionSlipNFlip
| Field | Type | Description |
| --- | --- | --- |
| `3017ADE1` | Uint32 | field_0 |
| `F3AC387F` | Uint32 | field_4 |
| `B427D664` | Uint32 | field_8 |

### SLdrSeaLionSlipNStop
This struct does not have any fields

### SLdrSeaLionTossAttack
| Field | Type | Description |
| --- | --- | --- |
| `81F6D1A8` | [List]&lt;[SLdrSeaLionTossAttackTypeData](DKCTF-Ldr-Types-(Q-Z)#sldrsealiontossattacktypedata)&gt; | field_0 |

### SLdrSeaLionTossAttackTypeData
| Field | Type | Description |
| --- | --- | --- |
| `EF713288` | Uint32 | field_0 |
| `BA29AF85` | [List]&lt;Int32&gt; | field_4 |
| `15F36367` | [Property] | field_10 |

### SLdrSeaLionTurboSlide
This struct does not have any fields

### SLdrSeaLionWheel
| Field | Type | Description |
| --- | --- | --- |
| `A1D7CB70` | Uint32 | field_0 |

### SLdrShopData
| Field | Type | Description |
| --- | --- | --- |
| `21506BDD` | [CObjectId] | field_0 |
| `4F21FA6D` | [List]&lt;[SLdrShopItemCost](DKCTF-Ldr-Types-(Q-Z)#sldrshopitemcost)&gt; | field_10 |
| `FB7D71BB` | [List]&lt;Float&gt; | field_1C |

### SLdrShopInstance
| Field | Type | Description |
| --- | --- | --- |
| `AE3D1465` | [enum_10069760](DKCTF-Ldr-Enums#enum_10069760) | field_0 |

### SLdrShopItemCost
| Field | Type | Description |
| --- | --- | --- |
| `69532C37` | [enum_100726a8](DKCTF-Ldr-Enums#enum_100726a8) | field_0 |
| `48E4AC9B` | Uint32 | field_4 |
| `EE43C4F6` | Uint32 | field_8 |

### SLdrSidescrollPositionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `C728E92F` | [Property] | field_0 |
| `53883EAA` | [Property] | field_8 |
| `21021144` | [Property] | field_10 |
| `4587B134` | [SLdrSidescrollSwitchBehaviorData](DKCTF-Ldr-Types-(Q-Z)#sldrsidescrollswitchbehaviordata) | field_18 |

### SLdrSidescrollSwitchBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `A68FA0AA` | Float | field_0 |
| `303AF1B7` | Bool | field_4 |
| `177E0871` | Float | field_8 |
| `09FF452B` | Float | field_C |

### SLdrSidescrollerTrackingBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `70CD7014` | [enum_1007c900](DKCTF-Ldr-Enums#enum_1007c900) | field_0 |
| `0BC97B70` | Bool | field_4 |
| `EC619E4F` | Bool | field_5 |

### SLdrSimpleFont
| Field | Type | Description |
| --- | --- | --- |
| `4B981B72` | [CObjectId] | field_0 |
| `EA236D40` | [List]&lt;[SLdrSimpleFontGlyph](DKCTF-Ldr-Types-(Q-Z)#sldrsimplefontglyph)&gt; | field_10 |

### SLdrSimpleFontGlyph
| Field | Type | Description |
| --- | --- | --- |
| `9AE7C4FD` | Uint32 | field_0 |
| `9E09095C` | Uint32 | field_4 |
| `5CEF1CA5` | Uint32 | field_8 |
| `9ED234FB` | Uint32 | field_C |
| `ED4ED4D4` | Uint32 | field_10 |
| `67E91E2B` | Uint32 | field_14 |
| `D264B5FF` | Uint32 | field_18 |
| `381840AE` | Uint32 | field_1C |
| `C77B8F17` | Uint32 | field_20 |
| `7F71F7E6` | Bool | field_24 |
| `EA757263` | Bool | field_25 |
| `27E4B27D` | Bool | field_26 |
| `68E1BF34` | Bool | field_27 |

### SLdrSimpleMotionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `A3625DBD` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_0 |
| `D5D1527B` | Bool | field_1C |
| `AE2B6BD0` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_20 |
| `AB048300` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_3C |
| `8C8F86DF` | Float | field_58 |
| `0AFD411D` | Float | field_5C |
| `91B10398` | Float | field_60 |

### SLdrSimpleShadow
| Field | Type | Description |
| --- | --- | --- |
| `9684F4B8` | Bool | field_0 |
| `6AA40102` | Bool | field_1 |
| `8B95978E` | Bool | field_2 |
| `67DFF0B3` | [CObjectId] | field_4 |
| `E1811B8E` | [String] | field_14 |
| `C673B016` | [SLdrLightDistanceAttenuation](DKCTF-Ldr-Types-(D-O)#sldrlightdistanceattenuation) | field_20 |
| `BB4200A9` | [SLdrLightDistanceAttenuation](DKCTF-Ldr-Types-(D-O)#sldrlightdistanceattenuation) | field_2C |
| `58892B35` | Float | field_38 |
| `017940E8` | Float | field_3C |
| `C02C6C18` | Float | field_40 |
| `EEBB5E9B` | Float | field_44 |
| `DA756041` | Float | field_48 |
| `C9444A0F` | Float | field_4C |
| `A97D28EA` | Float | field_50 |
| `AA1FBAAE` | Float | field_54 |
| `4A31B0D9` | Float | field_58 |
| `E2D25248` | Uint32 | field_5C |
| `E950006D` | Float | field_60 |

### SLdrSimpleSound
| Field | Type | Description |
| --- | --- | --- |
| `AA1F804C` | [SLdrTunableSoundData](DKCTF-Ldr-Types-(Q-Z)#sldrtunablesounddata) | field_0 |

### SLdrSkinSwap
| Field | Type | Description |
| --- | --- | --- |
| `722BE25B` | String | field_0 |

### SLdrSound
| Field | Type | Description |
| --- | --- | --- |
| `D7B241B2` | [CObjectId] | field_0 |
| `5DC7081F` | Float | field_10 |
| `2E87D6B5` | Float | field_14 |
| `0B9AD3F2` | Float | field_18 |
| `43095078` | Float | field_1C |
| `23B7522B` | Float | field_20 |
| `0A53BEA7` | Float | field_24 |
| `AD74FFFA` | Float | field_28 |
| `163F8E09` | Float | field_2C |
| `B2B2A775` | Float | field_30 |
| `C4D943B4` | Bool | field_34 |
| `0D0C5102` | Bool | field_35 |
| `57FA18FB` | Bool | field_36 |
| `36623ED9` | Bool | field_37 |
| `0195EE0B` | Bool | field_38 |
| `ABE04FCF` | Bool | field_39 |
| `97A8C9A0` | Bool | field_3A |
| `30E11FE0` | Bool | field_3B |
| `31CAE15B` | Bool | field_3C |
| `86505DDB` | Float | field_40 |
| `CFB4AF60` | Float | field_44 |
| `16FC82FA` | Float | field_48 |
| `CDD286CB` | Float | field_4C |
| `B9A442DB` | Float | field_50 |
| `6D965207` | Float | field_54 |
| `1DE4FDF8` | [CVector3f] | field_58 |
| `1BACE1B0` | Bool | field_64 |
| `E8D9A871` | Bool | field_65 |

### SLdrSpawnOverride
| Field | Type | Description |
| --- | --- | --- |
| `15B0C853` | Bool | field_0 |
| `F65FDA22` | Bool | field_1 |
| `2787E2D9` | Float | field_4 |
| `5538D27F` | Float | field_8 |
| `A3660994` | [enum_1006dbd0](DKCTF-Ldr-Enums#enum_1006dbd0) | field_C |
| `96E53D4C` | Bool | field_10 |
| `9CD60DA5` | Bool | field_11 |
| `7B2C3B21` | Float | field_14 |
| `E2F60E33` | Float | field_18 |
| `D5814E74` | Bool | field_1C |
| `40977674` | Float | field_20 |
| `C730B3DF` | Float | field_24 |
| `870FA6B7` | Float | field_28 |

### SLdrSpawnPoint
| Field | Type | Description |
| --- | --- | --- |
| `003F3AA5` | Bool | field_0 |
| `A4A9E173` | Bool | field_1 |
| `2FF0D3D7` | Bool | field_2 |
| `93F57959` | Bool | field_3 |
| `B3393DC3` | Bool | field_4 |
| `271AD75A` | Bool | field_5 |
| `A7D6A5C5` | Bool | field_6 |
| `910115A9` | Bool | field_7 |
| `B65E23FD` | Bool | field_8 |
| `F18159E2` | Bool | field_9 |
| `946F02BF` | Bool | field_A |

### SLdrSphereShape
| Field | Type | Description |
| --- | --- | --- |
| `3A66CBF2` | Float | field_0 |
| `C6DF0354` | [CVector3f] | field_4 |

### SLdrSphereShapeData
| Field | Type | Description |
| --- | --- | --- |
| `1D62D49D` | [CVector3f] | field_0 |
| `9988156A` | Float | field_C |
| `8BF22D17` | Bool | field_10 |

### SLdrSplineMotion
| Field | Type | Description |
| --- | --- | --- |
| `5E36053E` | Float | field_0 |
| `DEDC25FB` | Float | field_4 |
| `6107788C` | Bool | field_8 |
| `A7DF6480` | Bool | field_9 |
| `C23141A6` | Bool | field_A |
| `E99D9D07` | Bool | field_B |
| `24E071BC` | Bool | field_C |
| `5500056C` | Bool | field_D |
| `84EE70B1` | Bool | field_E |
| `9878D30B` | Bool | field_F |
| `B90B0615` | Bool | field_10 |
| `024C807F` | [Property] | field_14 |
| `ADB0BFA9` | [Property] | field_1C |
| `5FFEF3FC` | [Property] | field_24 |

### SLdrSplineMotionTimeJumpMomentumOverride
| Field | Type | Description |
| --- | --- | --- |
| `96B9B2F7` | [CMayaSpline] | field_0 |

### SLdrSplineTrackerData
| Field | Type | Description |
| --- | --- | --- |
| `1336C96F` | [enum_1007e130](DKCTF-Ldr-Enums#enum_1007e130) | field_0 |
| `1E0C6428` | [enum_10079b9c](DKCTF-Ldr-Enums#enum_10079b9c) | field_4 |
| `C77CF8AD` | [enum_10077550](DKCTF-Ldr-Enums#enum_10077550) | field_8 |
| `5E5AC3D4` | [enum_1007a89c](DKCTF-Ldr-Enums#enum_1007a89c) | field_C |
| `7ADC5140` | [enum_1007a8ac](DKCTF-Ldr-Enums#enum_1007a8ac) | field_10 |
| `FE32852D` | Bool | field_14 |
| `9714EEA0` | Bool | field_15 |
| `3CACE8F7` | Float | field_18 |

### SLdrSpringConvergenceData
| Field | Type | Description |
| --- | --- | --- |
| `B8F2FEE8` | Bool | field_0 |
| `9881DB50` | Float | field_4 |
| `7B4DF5DB` | Float | field_8 |
| `DEAEFE7C` | Float | field_C |
| `3E186CD0` | Float | field_10 |
| `05FDBD37` | Float | field_14 |

### SLdrSquawks
| Field | Type | Description |
| --- | --- | --- |
| `A4E5E13B` | [CObjectId] | field_0 |
| `530C5F0E` | Float | field_10 |
| `32B12B82` | Float | field_14 |

### SLdrSquawksProxy
| Field | Type | Description |
| --- | --- | --- |
| `4F0532E0` | Float | field_0 |
| `8D0A6ADF` | Float | field_4 |

### SLdrStackData
| Field | Type | Description |
| --- | --- | --- |
| `80863600` | [List]&lt;Int32&gt; | field_0 |
| `25C24838` | [List]&lt;Int32&gt; | field_C |
| `D07B452F` | String | field_18 |
| `C2F0EF34` | Float | field_24 |
| `880DCB01` | [String] | field_28 |

### SLdrStaticCollision
| Field | Type | Description |
| --- | --- | --- |
| `C6793AF2` | [CObjectId] | field_0 |

### SLdrStreamedMovie
| Field | Type | Description |
| --- | --- | --- |
| `884C3906` | [String] | field_0 |
| `769AFB75` | Float | field_C |
| `89390DF2` | Float | field_10 |
| `D70874AD` | Bool | field_14 |
| `27646A78` | Float | field_18 |
| `334FA053` | Float | field_1C |
| `562665EF` | Bool | field_20 |
| `A4C93CE3` | Bool | field_21 |

### SLdrSummersaultSlamAttackParameters
| Field | Type | Description |
| --- | --- | --- |
| `70BCEADE` | Float | field_0 |
| `84D664D2` | [enum_1009c43c](DKCTF-Ldr-Enums#enum_1009c43c) | field_4 |

### SLdrSummersaultSlamAttackSequence
| Field | Type | Description |
| --- | --- | --- |
| `7DC48D74` | [List]&lt;[SLdrSummersaultSlamAttackParameters](DKCTF-Ldr-Types-(Q-Z)#sldrsummersaultslamattackparameters)&gt; | field_0 |

### SLdrSuperCombinedAbilityData
| Field | Type | Description |
| --- | --- | --- |
| `BE25D7F8` | [enum_10097070](DKCTF-Ldr-Enums#enum_10097070) | field_0 |

### SLdrSuperCombinedAbilityEmitter
| Field | Type | Description |
| --- | --- | --- |
| `163A2370` | Float | field_0 |

### SLdrSuperCombinedAbilityResponder
| Field | Type | Description |
| --- | --- | --- |
| `10043FF1` | [Property] | field_0 |

### SLdrSurfaceControl
| Field | Type | Description |
| --- | --- | --- |
| `C90670E4` | [Property] | field_0 |

### SLdrSurfaceFollowerMovementConfiguration
| Field | Type | Description |
| --- | --- | --- |
| `42F4AEEE` | Uint32 | field_0 |
| `456D87E4` | Uint32 | field_4 |

### SLdrSurfaceInputBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `5B095330` | [Property] | field_0 |
| `42FC0EC7` | [CMayaSpline] | field_8 |
| `AC41151C` | [Property] | field_38 |
| `80EE3E38` | [CMayaSpline] | field_40 |

### SLdrSurfacePositionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `2DD04E2F` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_0 |
| `F678B67D` | [CMayaSpline] | field_1C |
| `E3921435` | [CMayaSpline] | field_4C |
| `9DBB1BC6` | [CMayaSpline] | field_7C |

### SLdrSwimmer
| Field | Type | Description |
| --- | --- | --- |
| `48B0093B` | Bool | field_0 |
| `116D382A` | Bool | field_1 |

### SLdrSwingRope
| Field | Type | Description |
| --- | --- | --- |
| `789E6168` | Float | field_0 |
| `9E8B8FF6` | Float | field_4 |
| `588AC8D0` | Bool | field_8 |
| `77A7B389` | Bool | field_9 |
| `B41E33A6` | Bool | field_A |
| `E282AC15` | Float | field_C |
| `E77D8E74` | Bool | field_10 |
| `C0A80DC8` | [CMayaSpline] | field_14 |
| `2E8667DC` | Float | field_44 |
| `A348A13A` | Float | field_48 |
| `677850F2` | Bool | field_4C |
| `EA4E572A` | Bool | field_4D |
| `56AB0DCB` | [List]&lt;Int32&gt; | field_50 |
| `AB9D1D72` | Float | field_5C |
| `1BA7DFE0` | Float | field_60 |
| `3CDA8F0D` | Uint32 | field_64 |
| `D5B5CB81` | Float | field_68 |
| `3A03F379` | Float | field_6C |
| `29D6BF3B` | Float | field_70 |
| `5A8EEFB5` | Bool | field_74 |

### SLdrSwitch
| Field | Type | Description |
| --- | --- | --- |
| `FEB45495` | Bool | field_0 |
| `7E217C6F` | Bool | field_1 |

### SLdrTakeDamage
| Field | Type | Description |
| --- | --- | --- |
| `75464B80` | Bool | field_0 |
| `96605CB3` | Float | field_4 |

### SLdrTargetBoundingBoxSizeCameraDataInput
| Field | Type | Description |
| --- | --- | --- |
| `3CB545E3` | Bool | field_0 |
| `75BC1920` | Bool | field_1 |
| `FEAF5364` | Bool | field_2 |

### SLdrTargetOrientationSplineControl
| Field | Type | Description |
| --- | --- | --- |
| `93ED840A` | [enum_1007e8bc](DKCTF-Ldr-Enums#enum_1007e8bc) | field_0 |
| `B86CA24D` | [CVector3f] | field_4 |
| `D0D8FCC9` | Bool | field_10 |
| `BD2A15A5` | Bool | field_11 |
| `3A5E0515` | Float | field_14 |
| `6C314DFE` | Bool | field_18 |
| `6F205448` | [SLdrConvergence](DKCTF-Ldr-Types-(A-C)#sldrconvergence) | field_1C |

### SLdrTargetSelector
| Field | Type | Description |
| --- | --- | --- |
| `B7335A41` | Float | field_0 |
| `F7B17D7F` | Float | field_4 |
| `2CB30418` | Float | field_8 |
| `352F589D` | Float | field_C |
| `28F0DF29` | Bool | field_10 |
| `954205C4` | Float | field_14 |
| `ED03CF36` | Float | field_18 |
| `BF28BBAD` | [SLdrTargetingFilters](DKCTF-Ldr-Types-(Q-Z)#sldrtargetingfilters) | field_1C |
| `6FFF04A2` | Bool | field_1F |

### SLdrTargetSelectorLinked
| Field | Type | Description |
| --- | --- | --- |
| `D5510F90` | Float | field_0 |

### SLdrTargetSelectorOffScreen
| Field | Type | Description |
| --- | --- | --- |
| `E8FB1CA5` | Float | field_0 |
| `061F1E2E` | Bool | field_4 |
| `F3D9F833` | Float | field_8 |

### SLdrTargetSelectorRaycast
| Field | Type | Description |
| --- | --- | --- |
| `29B565A4` | [CVector3f] | field_0 |
| `1F8B7B9A` | Float | field_C |
| `8833E91E` | [CVector3f] | field_10 |
| `C8F81452` | [SLdrCollisionFilters](DKCTF-Ldr-Types-(A-C)#sldrcollisionfilters) | field_1C |
| `1B28C161` | [SLdrCollisionFilters](DKCTF-Ldr-Types-(A-C)#sldrcollisionfilters) | field_29 |
| `901AA321` | Bool | field_36 |

### SLdrTargetedWanderSplineLengthTargeting
| Field | Type | Description |
| --- | --- | --- |
| `BB813ED6` | Float | field_0 |
| `AFCD1695` | Float | field_4 |

### SLdrTargetedWanderTargetSelectorTargeting
This struct does not have any fields

### SLdrTargetingData
| Field | Type | Description |
| --- | --- | --- |
| `FB23D3A7` | Float | field_0 |
| `9D10B215` | Float | field_4 |
| `8119AB3E` | Bool | field_8 |
| `2FC94252` | [Property] | field_C |

### SLdrTargetingFilters
| Field | Type | Description |
| --- | --- | --- |
| `B45FEDBA` | Bool | field_0 |
| `8196E839` | Bool | field_1 |
| `FAEEE581` | Bool | field_2 |

### SLdrTerrainAlignment
| Field | Type | Description |
| --- | --- | --- |
| `5E3E4EE0` | Float | field_0 |
| `D324C1A8` | Float | field_4 |
| `E7941E35` | Float | field_8 |
| `25868F84` | Float | field_C |
| `27C8A3CC` | Float | field_10 |
| `C9326E95` | Bool | field_14 |

### SLdrTerrainAlignmentData
| Field | Type | Description |
| --- | --- | --- |
| `32BFDBD3` | Bool | field_0 |
| `E8B2FC62` | Bool | field_1 |
| `B47944E7` | Float | field_4 |
| `59AD0706` | Float | field_8 |
| `7409CE5E` | Float | field_C |
| `DE1E3955` | Float | field_10 |
| `9B4ADCC7` | Float | field_14 |
| `7270324A` | Float | field_18 |
| `DA546AA4` | [enum_1007a998](DKCTF-Ldr-Enums#enum_1007a998) | field_1C |

### SLdrThrownLandingConfiguration
| Field | Type | Description |
| --- | --- | --- |
| `6269127F` | [enum_1007e0f8](DKCTF-Ldr-Enums#enum_1007e0f8) | field_0 |
| `B876025C` | Bool | field_4 |

### SLdrTimeKeyframe
| Field | Type | Description |
| --- | --- | --- |
| `68928B8B` | Float | field_0 |

### SLdrTimer
| Field | Type | Description |
| --- | --- | --- |
| `651D6DFD` | Float | field_0 |
| `800E060E` | Float | field_4 |
| `72C7F9F4` | Bool | field_8 |
| `3459BF46` | Bool | field_9 |

### SLdrTimerAnimationGridParamProvider
This struct does not have any fields

### SLdrTimerSequence
| Field | Type | Description |
| --- | --- | --- |
| `A835FD69` | [CTimelineData] | field_0 |
| `C1B65ED5` | Float | field_C |
| `AF069EF4` | Float | field_10 |
| `9C5CE296` | Float | field_14 |
| `84B0B3FB` | Bool | field_18 |
| `61E5ABE2` | Bool | field_19 |
| `07A19707` | Bool | field_1A |

### SLdrTippy
| Field | Type | Description |
| --- | --- | --- |
| `69277E45` | Uint32 | field_0 |
| `523AFADF` | Uint32 | field_4 |
| `39C657FA` | Uint32 | field_8 |
| `3857484E` | Float | field_C |
| `C10C6303` | Float | field_10 |
| `56FD0874` | Float | field_14 |
| `F47D0542` | Float | field_18 |
| `4A594E9C` | Float | field_1C |
| `79FA408D` | Float | field_20 |
| `C32E64C7` | Float | field_24 |
| `CBDCF987` | [CMayaSpline] | field_28 |
| `397ECF2B` | Float | field_58 |
| `8951F6C0` | [CMayaSpline] | field_5C |
| `6C431204` | [CObjectId] | field_8C |
| `DDA27363` | [CObjectId] | field_9C |
| `1E36A06D` | [CObjectId] | field_AC |
| `131C967A` | Float | field_BC |
| `A0DB62E0` | [CMayaSpline] | field_C0 |
| `7F7D75C3` | [CMayaSpline] | field_F0 |
| `352EEF1E` | [CMayaSpline] | field_120 |
| `41980435` | [CMayaSpline] | field_150 |
| `1FFEF09E` | [CMayaSpline] | field_180 |

### SLdrTireBounce
| Field | Type | Description |
| --- | --- | --- |
| `8DB763DF` | Bool | field_0 |
| `37A250DF` | [SLdrBounceeData](DKCTF-Ldr-Types-(A-C)#sldrbounceedata) | field_4 |

### SLdrTouchSet
| Field | Type | Description |
| --- | --- | --- |
| `7CEBD34B` | Bool | field_0 |
| `DB795928` | Bool | field_1 |
| `DA70D67F` | Bool | field_2 |

### SLdrTouchableTrigger
| Field | Type | Description |
| --- | --- | --- |
| `B3DF0D94` | [List]&lt;[Property]&gt; | field_0 |

### SLdrToucher
| Field | Type | Description |
| --- | --- | --- |
| `437BC1BF` | Bool | field_0 |
| `C7463BD8` | Bool | field_1 |
| `8E6452AD` | Bool | field_2 |
| `D24C2C1F` | Bool | field_3 |
| `BAED31C5` | Bool | field_4 |
| `A157523F` | Bool | field_5 |
| `01E31C3A` | Bool | field_6 |
| `0BB9F564` | Bool | field_7 |
| `730677B3` | Bool | field_8 |

### SLdrTraceObject
This struct does not have any fields

### SLdrTransform
| Field | Type | Description |
| --- | --- | --- |
| `EB08B8D9` | [CVector3f] | field_0 |
| `F34C7E99` | [CVector3f] | field_C |
| `080BE1C6` | [CVector3f] | field_18 |

### SLdrTransformCameraHintBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `27BC3778` | Bool | field_0 |
| `0E75F616` | Bool | field_1 |

### SLdrTriggerDetectionModifiers
| Field | Type | Description |
| --- | --- | --- |
| `0FF6D177` | Bool | field_0 |
| `38F63E1C` | Bool | field_1 |
| `C4866ADA` | Bool | field_2 |
| `0B9BFBA8` | Bool | field_3 |
| `46739B9B` | Bool | field_4 |
| `7E8E8CA0` | Bool | field_5 |
| `594CAD85` | Bool | field_6 |
| `CDC597D7` | Bool | field_7 |
| `CCD32C6D` | Bool | field_8 |
| `E26CEDE8` | Bool | field_9 |
| `4E44CE5A` | Bool | field_A |
| `644B3B67` | Bool | field_B |
| `708D98D7` | Bool | field_C |
| `8D2E8582` | Bool | field_D |
| `031A5E95` | Bool | field_E |
| `A8A9B1E4` | Bool | field_F |
| `D1B6468B` | Bool | field_10 |
| `FD517441` | Bool | field_11 |
| `44BEA0F1` | Bool | field_12 |
| `DD2A6CC7` | Bool | field_13 |
| `A3986961` | Bool | field_14 |
| `57F6ABCE` | Bool | field_15 |
| `52B8A8F1` | Bool | field_16 |

### SLdrTriggerDetectionObjectTypes
| Field | Type | Description |
| --- | --- | --- |
| `D3C335E2` | Bool | field_0 |
| `2201B0D4` | Bool | field_1 |
| `8B2F7C8F` | Bool | field_2 |
| `46AC2521` | Bool | field_3 |
| `32FD1EE2` | Bool | field_4 |
| `FF073C50` | Bool | field_5 |
| `9FDD805B` | Bool | field_6 |
| `5EDCB505` | Bool | field_7 |
| `2E64F351` | Bool | field_8 |
| `D272AD06` | Bool | field_9 |
| `6002E199` | Bool | field_A |
| `50B20397` | Bool | field_B |
| `806C702D` | Bool | field_C |

### SLdrTriggerForce
| Field | Type | Description |
| --- | --- | --- |
| `628170E3` | [Property] | field_0 |
| `A689634E` | Float | field_8 |
| `AF3B732D` | Float | field_C |
| `1E3DEDB3` | Float | field_10 |
| `6EBFF5DB` | Float | field_14 |
| `295F593D` | Bool | field_18 |

### SLdrTriggerLogic
| Field | Type | Description |
| --- | --- | --- |
| `0C41E789` | [SLdrTriggerDetectionObjectTypes](DKCTF-Ldr-Types-(Q-Z)#sldrtriggerdetectionobjecttypes) | field_0 |
| `C68EB3B5` | [SLdrTriggerDetectionModifiers](DKCTF-Ldr-Types-(Q-Z)#sldrtriggerdetectionmodifiers) | field_D |
| `D4FB303B` | [SLdrTriggerDetectionModifiers](DKCTF-Ldr-Types-(Q-Z)#sldrtriggerdetectionmodifiers) | field_24 |
| `06A6023B` | [SLdrTriggerMiscOptions](DKCTF-Ldr-Types-(Q-Z)#sldrtriggermiscoptions) | field_3B |

### SLdrTriggerMiscOptions
| Field | Type | Description |
| --- | --- | --- |
| `BD8A224F` | Bool | field_0 |
| `07E569B6` | Bool | field_1 |
| `04360C56` | Bool | field_2 |
| `8C130903` | Bool | field_3 |
| `4B48B759` | Bool | field_4 |
| `251E055B` | Bool | field_5 |
| `54DE0778` | Bool | field_6 |
| `AABB273A` | Bool | field_7 |

### SLdrTunableSoundData
| Field | Type | Description |
| --- | --- | --- |
| `91B94311` | [CObjectId] | field_0 |
| `13D57890` | [CMayaSpline] | field_10 |
| `0D28AC5D` | [CMayaSpline] | field_40 |
| `0B06D9D8` | [CMayaSpline] | field_70 |

### SLdrUICameraSelector
| Field | Type | Description |
| --- | --- | --- |
| `EE54067C` | [String] | field_0 |

### SLdrUVTransform
| Field | Type | Description |
| --- | --- | --- |
| `C809C7E7` | Bool | field_0 |
| `E5F35534` | Bool | field_1 |
| `1824CC0D` | Bool | field_2 |
| `BDF21432` | Bool | field_3 |
| `F2CF9ED7` | [CMayaSpline] | field_4 |

### SLdrVelocityConvergenceData
| Field | Type | Description |
| --- | --- | --- |
| `6F50CD2F` | Float | field_0 |
| `CBF76CB1` | Float | field_4 |
| `74756515` | Float | field_8 |
| `D2255C78` | Float | field_C |

### SLdrVerticalLeadPositionBehaviorData
| Field | Type | Description |
| --- | --- | --- |
| `F63258ED` | [CMayaSpline] | field_0 |
| `3D1CE411` | Bool | field_30 |
| `F6ACB621` | Bool | field_31 |
| `3F3A857B` | Bool | field_32 |
| `9FD2CD1C` | Bool | field_33 |
| `284033E7` | Float | field_34 |
| `1AE52C3E` | Float | field_38 |

### SLdrWarusKing
| Field | Type | Description |
| --- | --- | --- |
| `7AE6F3A7` | [List]&lt;[Property]&gt; | field_0 |

### SLdrWarusKingActionPhase
| Field | Type | Description |
| --- | --- | --- |
| `494BDA1A` | Float | field_0 |
| `11DC3A2D` | [List]&lt;[Property]&gt; | field_4 |
| `7FB5C8AD` | [Property] | field_10 |

### SLdrWarusKingAvalanche
| Field | Type | Description |
| --- | --- | --- |
| `0C4CD0AB` | Uint32 | field_0 |
| `D6DC19FF` | Uint32 | field_4 |
| `54DDE275` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_8 |

### SLdrWarusKingBlockTriggerEventData
| Field | Type | Description |
| --- | --- | --- |
| `48BE9B73` | [enum_10093c7c](DKCTF-Ldr-Enums#enum_10093c7c) | field_0 |
| `FE656070` | Float | field_4 |
| `EE09CF3A` | Float | field_8 |

### SLdrWarusKingBullCharge
| Field | Type | Description |
| --- | --- | --- |
| `59D312F5` | Uint32 | field_0 |
| `80C384F6` | Uint32 | field_4 |
| `81B9B99E` | Float | field_8 |
| `223B2B00` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_C |
| `3D37343D` | [enum_10075eb8](DKCTF-Ldr-Enums#enum_10075eb8) | field_10 |
| `28E2D34F` | Uint32 | field_14 |
| `EA484A74` | Float | field_18 |

### SLdrWarusKingControllerData
| Field | Type | Description |
| --- | --- | --- |
| `48A88496` | [String] | field_0 |
| `8593241C` | [String] | field_C |
| `5F5D406C` | Float | field_18 |
| `6BB0A18A` | Uint32 | field_1C |
| `D31F6CF2` | Float | field_20 |
| `37022809` | Float | field_24 |
| `D0233EE1` | Float | field_28 |
| `625D4CA5` | Float | field_2C |
| `D5C0F8CB` | String | field_30 |
| `CF37FFFA` | [List]&lt;[SLdrWarusKingActionPhase](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingactionphase)&gt; | field_3C |

### SLdrWarusKingIceStorm
| Field | Type | Description |
| --- | --- | --- |
| `5BED34F8` | Uint32 | field_0 |
| `B534B7CD` | Uint32 | field_4 |
| `2EF0E3F2` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_8 |
| `975176CE` | [SLdrWarusKingSupportEventSet](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupporteventset) | field_C |

### SLdrWarusKingIcyBlast
| Field | Type | Description |
| --- | --- | --- |
| `58A97186` | Uint32 | field_0 |
| `A0A0C2B1` | Uint32 | field_4 |
| `7CBF015B` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_8 |
| `F1F1A232` | Uint32 | field_C |
| `2F7AAC82` | [enum_100761b0](DKCTF-Ldr-Enums#enum_100761b0) | field_10 |
| `500AD23A` | [SLdrWarusKingIcyBlastProjectileSequenceData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingicyblastprojectilesequencedata) | field_14 |
| `DB8E0AB7` | [SLdrWarusKingIcyBlastProjectileSequenceData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingicyblastprojectilesequencedata) | field_20 |

### SLdrWarusKingIcyBlastProjectileSequenceData
| Field | Type | Description |
| --- | --- | --- |
| `08F62C77` | [List]&lt;[Property]&gt; | field_0 |

### SLdrWarusKingMegaQuake
| Field | Type | Description |
| --- | --- | --- |
| `9C7DA691` | Uint32 | field_0 |
| `3D2EB87B` | Uint32 | field_4 |
| `2365184B` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_8 |
| `CF44AEE5` | [enum_10076330](DKCTF-Ldr-Enums#enum_10076330) | field_C |
| `0397BF2C` | Bool | field_10 |
| `8511693F` | [List]&lt;[SLdrWarusKingMegaQuakeBlockTriggerEventData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingmegaquakeblocktriggereventdata)&gt; | field_14 |
| `80F517C5` | [SLdrWarusKingBlockTriggerEventData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingblocktriggereventdata) | field_20 |
| `5695588E` | [List]&lt;Float&gt; | field_2C |

### SLdrWarusKingMegaQuakeBlockTriggerEventData
| Field | Type | Description |
| --- | --- | --- |
| `EF150125` | NWarusKing::EMegaQuakeBlockTriggerEvent | field_0 |

### SLdrWarusKingRageStomp
| Field | Type | Description |
| --- | --- | --- |
| `275BB07F` | Uint32 | field_0 |
| `6FAA40F7` | Uint32 | field_4 |
| `2183BF8A` | Uint32 | field_8 |
| `1E7FA1BD` | Float | field_C |
| `1E60B920` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_10 |
| `4E567B1C` | [SLdrWarusKingStompPositionSet](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingstomppositionset) | field_14 |

### SLdrWarusKingRoyalRumble
| Field | Type | Description |
| --- | --- | --- |
| `CC45EC2F` | Uint32 | field_0 |
| `1597ECD9` | Uint32 | field_4 |
| `B72B541F` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_8 |
| `3130A204` | [SLdrWarusKingBlockTriggerEventData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingblocktriggereventdata) | field_C |

### SLdrWarusKingRoyalStomp
| Field | Type | Description |
| --- | --- | --- |
| `2538852B` | Uint32 | field_0 |
| `ED3D2E6A` | Uint32 | field_4 |
| `D3D6F75E` | Uint32 | field_8 |
| `ED3D03E3` | Float | field_C |
| `AD300FD1` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_10 |
| `11BB9E37` | [SLdrWarusKingBlockTriggerEventData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingblocktriggereventdata) | field_14 |

### SLdrWarusKingSiegeHorn
| Field | Type | Description |
| --- | --- | --- |
| `C680F66E` | Uint32 | field_0 |
| `FC2217F9` | Float | field_4 |
| `793EFEC7` | Float | field_8 |
| `D59141D3` | Float | field_C |
| `3BAA0B40` | Uint32 | field_10 |
| `AEE481F4` | Float | field_14 |
| `531ADBEB` | [enum_10075d28](DKCTF-Ldr-Enums#enum_10075d28) | field_18 |
| `F92C1FBA` | Bool | field_1C |
| `36799125` | [SLdrWarusKingSupportEventSet](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupporteventset) | field_20 |

### SLdrWarusKingStompPosition
| Field | Type | Description |
| --- | --- | --- |
| `DF204396` | [List]&lt;Int32&gt; | field_0 |

### SLdrWarusKingStompPositionSet
| Field | Type | Description |
| --- | --- | --- |
| `12C1F170` | [List]&lt;[SLdrWarusKingStompPosition](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingstompposition)&gt; | field_0 |

### SLdrWarusKingSupportEvent
| Field | Type | Description |
| --- | --- | --- |
| `D2ED546B` | Uint32 | field_0 |
| `879CDF3D` | Uint32 | field_4 |
| `132E0349` | Float | field_8 |
| `3DA3A8CA` | Float | field_C |

### SLdrWarusKingSupportEventData
| Field | Type | Description |
| --- | --- | --- |
| `583800E1` | Float | field_0 |
| `E44C9B91` | [List]&lt;[SLdrWarusKingSupportEvent](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupportevent)&gt; | field_4 |

### SLdrWarusKingSupportEventSet
| Field | Type | Description |
| --- | --- | --- |
| `A7A9BF19` | [SLdrWarusKingSupportEventSetData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupporteventsetdata) | field_0 |
| `5C5E19B8` | [List]&lt;[SLdrWarusKingSupportEventSetData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupporteventsetdata)&gt; | field_10 |
| `0EBB7F47` | Float | field_1C |
| `61CBE78F` | Float | field_20 |
| `4248D791` | Bool | field_24 |

### SLdrWarusKingSupportEventSetData
| Field | Type | Description |
| --- | --- | --- |
| `1634C1D2` | [enum_10076330](DKCTF-Ldr-Enums#enum_10076330) | field_0 |
| `0A892512` | [List]&lt;[SLdrWarusKingSupportEventData](DKCTF-Ldr-Types-(Q-Z)#sldrwaruskingsupporteventdata)&gt; | field_4 |

### SLdrWarusKingSupportObjectMovementConfiguration
| Field | Type | Description |
| --- | --- | --- |
| `8B8E8CEB` | Float | field_0 |
| `F15AF695` | [enum_1007e0f8](DKCTF-Ldr-Enums#enum_1007e0f8) | field_4 |

### SLdrWaterCurrentVolume
| Field | Type | Description |
| --- | --- | --- |
| `6251B7B1` | Float | field_0 |
| `88BD204A` | Float | field_4 |
| `27BE849A` | [enum_1001693c](DKCTF-Ldr-Enums#enum_1001693c) | field_8 |
| `18410943` | [CVector3f] | field_C |
| `38D7A07F` | Float | field_18 |
| `5E2DE3D6` | Float | field_1C |
| `B57D7678` | Float | field_20 |
| `A39E2D21` | Float | field_24 |
| `CBE00DD9` | Float | field_28 |
| `07CE4F8A` | Float | field_2C |
| `CFE840DA` | Float | field_30 |
| `4EEB92CE` | Float | field_34 |
| `9698CE8A` | Bool | field_38 |
| `CD09DFCF` | Float | field_3C |
| `0275B820` | Float | field_40 |
| `F105C65E` | [CVector3f] | field_44 |
| `B1BD1BFB` | Bool | field_50 |
| `4802903C` | Bool | field_51 |
| `1F1AC8CE` | [CMayaSpline] | field_54 |
| `7638AE10` | [CMayaSpline] | field_84 |
| `A08F3F85` | [CMayaSpline] | field_B4 |
| `8D11E3D9` | [CMayaSpline] | field_E4 |
| `8B8AB602` | [CMayaSpline] | field_114 |
| `67F60251` | [CMayaSpline] | field_144 |
| `CE68B6BA` | [CMayaSpline] | field_174 |

### SLdrWaterDirection
| Field | Type | Description |
| --- | --- | --- |
| `B9303984` | Float | field_0 |
| `51F42492` | Float | field_4 |

### SLdrWaterFeatureFlags
| Field | Type | Description |
| --- | --- | --- |
| `8B294D2E` | Bool | field_0 |
| `68999D0E` | Bool | field_1 |
| `D7F0419B` | Bool | field_2 |
| `BF2C11DB` | Bool | field_3 |
| `F2D5D4BE` | Bool | field_4 |
| `FCFCE6E6` | Bool | field_5 |
| `1878894A` | Bool | field_6 |

### SLdrWaterFog
| Field | Type | Description |
| --- | --- | --- |
| `6F7355A3` | [CColor4f] | field_0 |
| `3B29E512` | Float | field_10 |

### SLdrWaterFresnel
| Field | Type | Description |
| --- | --- | --- |
| `FAA21CEB` | Float | field_0 |
| `5CDD63CE` | Float | field_4 |

### SLdrWaterMaterialData
| Field | Type | Description |
| --- | --- | --- |
| `E8969FAD` | [CColor4f] | field_0 |
| `E8878EE7` | [CColor4f] | field_10 |
| `50C8AC86` | Float | field_20 |
| `39EBE3DE` | Float | field_24 |
| `03E33F4B` | [SLdrWaterNormalMap](DKCTF-Ldr-Types-(Q-Z)#sldrwaternormalmap) | field_28 |
| `828A7993` | [SLdrWaterNormalMap](DKCTF-Ldr-Types-(Q-Z)#sldrwaternormalmap) | field_48 |
| `094EACF2` | [SLdrWaterReflection](DKCTF-Ldr-Types-(Q-Z)#sldrwaterreflection) | field_68 |
| `C5DDDE70` | [SLdrWaterRefraction](DKCTF-Ldr-Types-(Q-Z)#sldrwaterrefraction) | field_8C |
| `C72FE289` | [SLdrWaterSpecular](DKCTF-Ldr-Types-(Q-Z)#sldrwaterspecular) | field_94 |
| `BC1FC02D` | [SLdrWaterFresnel](DKCTF-Ldr-Types-(Q-Z)#sldrwaterfresnel) | field_A8 |
| `7982E07B` | [SLdrWaterFog](DKCTF-Ldr-Types-(Q-Z)#sldrwaterfog) | field_B0 |
| `81FFE012` | [SLdrWaterSurfaceExternalFog](DKCTF-Ldr-Types-(Q-Z)#sldrwatersurfaceexternalfog) | field_C4 |
| `7AB8E654` | [SLdrWaterUnderwaterFog](DKCTF-Ldr-Types-(Q-Z)#sldrwaterunderwaterfog) | field_E0 |
| `DCEE7D4D` | [SLdrWaterProjectedLightmapData](DKCTF-Ldr-Types-(Q-Z)#sldrwaterprojectedlightmapdata) | field_10C |
| `1A6AAC69` | [SLdrWaterRainDropRippleData](DKCTF-Ldr-Types-(Q-Z)#sldrwaterraindroprippledata) | field_11C |

### SLdrWaterNormalMap
| Field | Type | Description |
| --- | --- | --- |
| `90A143EF` | [CObjectId] | field_0 |
| `522ABD8A` | Float | field_10 |
| `D4483C7E` | Float | field_14 |
| `138DB2F0` | [SLdrWaterDirection](DKCTF-Ldr-Types-(Q-Z)#sldrwaterdirection) | field_18 |

### SLdrWaterProjectedLightmapData
| Field | Type | Description |
| --- | --- | --- |
| `797A7FF1` | [CObjectId] | field_0 |

### SLdrWaterRainDropRippleData
| Field | Type | Description |
| --- | --- | --- |
| `A61E08D3` | [CObjectId] | field_0 |
| `E4732770` | Float | field_10 |
| `5E94C719` | Float | field_14 |
| `E89F4385` | Float | field_18 |
| `C5DAD5EC` | Float | field_1C |
| `BC212B78` | Float | field_20 |
| `7B56B6DD` | Float | field_24 |
| `3BDA1181` | Float | field_28 |
| `6E5A8B34` | Float | field_2C |
| `851D5509` | Float | field_30 |
| `53160E29` | Float | field_34 |

### SLdrWaterReflection
| Field | Type | Description |
| --- | --- | --- |
| `8658ADDC` | [CObjectId] | field_0 |
| `E22EFEE4` | Float | field_10 |
| `36D9C405` | [CColor4f] | field_14 |

### SLdrWaterRefraction
| Field | Type | Description |
| --- | --- | --- |
| `07979D1E` | Bool | field_0 |
| `CEDAA6CA` | Float | field_4 |

### SLdrWaterRenderDecal
| Field | Type | Description |
| --- | --- | --- |
| `F47826C1` | [CObjectId] | field_0 |

### SLdrWaterRenderVolume
| Field | Type | Description |
| --- | --- | --- |
| `736E5890` | [CObjectId] | field_0 |
| `7470B292` | [CObjectId] | field_10 |
| `54F39685` | [SLdrWaterFeatureFlags](DKCTF-Ldr-Types-(Q-Z)#sldrwaterfeatureflags) | field_20 |
| `DA360B79` | [SLdrModelLightingData](DKCTF-Ldr-Types-(D-O)#sldrmodellightingdata) | field_28 |
| `30FBB790` | [SLdrWaterWaveParams](DKCTF-Ldr-Types-(Q-Z)#sldrwaterwaveparams) | field_44 |
| `0951BF3E` | [SLdrWaterWaveParams](DKCTF-Ldr-Types-(Q-Z)#sldrwaterwaveparams) | field_58 |
| `D1E9D29D` | [SLdrWaterMaterialData](DKCTF-Ldr-Types-(Q-Z)#sldrwatermaterialdata) | field_6C |

### SLdrWaterSpecular
| Field | Type | Description |
| --- | --- | --- |
| `B67ECFF7` | Float | field_0 |
| `1B025477` | [CColor4f] | field_4 |

### SLdrWaterSurfaceExternalFog
| Field | Type | Description |
| --- | --- | --- |
| `C4FCAE94` | Bool | field_0 |
| `1507EDF8` | [CColor4f] | field_4 |
| `84A499E2` | Float | field_14 |
| `EE0021AD` | Float | field_18 |

### SLdrWaterUnderwaterFog
| Field | Type | Description |
| --- | --- | --- |
| `44CD8AE7` | [CColor4f] | field_0 |
| `4A5AC8CA` | [CColor4f] | field_10 |
| `D13F7741` | Float | field_20 |
| `AE353E31` | Float | field_24 |
| `796308DD` | Float | field_28 |

### SLdrWaterVolume
| Field | Type | Description |
| --- | --- | --- |
| `4ACC0E01` | [SLdrWaterVolumeData](DKCTF-Ldr-Types-(Q-Z)#sldrwatervolumedata) | field_0 |

### SLdrWaterVolumeData
| Field | Type | Description |
| --- | --- | --- |
| `90B492AA` | [enum_10016a60](DKCTF-Ldr-Enums#enum_10016a60) | field_0 |
| `0261247E` | [enum_10079210](DKCTF-Ldr-Enums#enum_10079210) | field_4 |

### SLdrWaterWaveParams
| Field | Type | Description |
| --- | --- | --- |
| `D1EDD7B5` | Float | field_0 |
| `ABE1BACD` | Float | field_4 |
| `F6266364` | Float | field_8 |
| `4574DE4F` | Float | field_C |
| `921415EB` | Float | field_10 |

### SLdrWaypoint
| Field | Type | Description |
| --- | --- | --- |
| `F6A98696` | Float | field_0 |

### SLdrWaypointSpeedControl
| Field | Type | Description |
| --- | --- | --- |
| `B6CD1E94` | Float | field_0 |
| `5DC07BE6` | [enum_10082454](DKCTF-Ldr-Enums#enum_10082454) | field_4 |
| `88EAFFC2` | [enum_100822f8](DKCTF-Ldr-Enums#enum_100822f8) | field_8 |

### SLdrWeaponData
| Field | Type | Description |
| --- | --- | --- |
| `B36A06F2` | Bool | field_0 |

### SLdrWindWaker
| Field | Type | Description |
| --- | --- | --- |
| `EE53521F` | [CMayaSpline] | field_0 |

### SLdrWindWakerImpulseData
| Field | Type | Description |
| --- | --- | --- |
| `1D9217E7` | Float | field_0 |
| `40B318CB` | [CVector3f] | field_4 |
| `59A2D38E` | [CMayaSpline] | field_10 |
| `02798A3E` | [CMayaSpline] | field_40 |

### SLdrWindWakerImpulser
| Field | Type | Description |
| --- | --- | --- |
| `0550B4A7` | [SLdrWindWakerImpulseData](DKCTF-Ldr-Types-(Q-Z)#sldrwindwakerimpulsedata) | field_0 |

### SLdrWorldType
| Field | Type | Description |
| --- | --- | --- |
| `72BE7F31` | [enum_10013fdc](DKCTF-Ldr-Enums#enum_10013fdc) | field_0 |

### SLdrXYZPositionSplineControl
| Field | Type | Description |
| --- | --- | --- |
| `1677468F` | [CMayaSpline] | field_0 |
| `C85850CB` | [CMayaSpline] | field_30 |
| `75A2B772` | [CMayaSpline] | field_60 |
| `D8171987` | Bool | field_90 |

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