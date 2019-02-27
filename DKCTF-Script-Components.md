A level consists of components, each of which belongs to an entity (CEntityGOC). Most components have their attributes stored in a [loader struct](#loader-struct).

| Table of Contents |
| --- |
| [Interface Types](#interface-types) |
| [Component Types](#component-types) |

# Interface Types
Every component type belongs to an interface. If a component is not listed below, it doesn't have a special interface class.

| Hash | Component |
| --- | --- |
| `F7251CB6` | [IPlayerGOC](#iplayergoc) |
| `6C4F0858` | [IPhysicsGOC](#iphysicsgoc) |
| `93A8D5FF` | [IActorGOC](#iactorgoc) |
| `AA305C31` | [IGameHintGOC](#igamehintgoc) |
| `9564C5D8` | [ITouchableGOC](#itouchablegoc) |
| `1F4A183F` | [IAnimationGridParamProviderGOC](#ianimationgridparamprovidergoc) |
| `4EC74F7D` | [ICameraTargetGOC](#icameratargetgoc) |
| `6DEAFE0C` | [ITimerGOC](#itimergoc) |

### IPlayerGOC
| Components |
| --- |
| CPlayerGOC |

### IPhysicsGOC
| Components |
| --- |
| [CActorCollisionGOC](#cactorcollisiongoc) |
| CDynamicActorCollisionGOC |
| CCharacterPrimitivesCollisionGOC |

### IActorGOC
| Components |
| --- |
| [CCreatureGOC](#ccreaturegoc) |
| CSeaLionGOC |
| COwlGOC |
| CBaboonGOC |
| CPufferFishGOC |
| CPolarBearGOC |
| CWarusKingGOC |

### IGameHintGOC
| Components |
| --- |
| CCameraHintGOC |

### ITouchableGOC
| Components |
| --- |
| CToucherGOC |
| CTouchSetGOC |
| CTouchableTriggerGOC |
| CPlayerActionDetecterGOC |
| CPoiObjectGOC |

## IAnimationGridParamProviderGOC
| Components |
| --- |
| CTimerAnimationGridParamProviderGOC |

## ICameraTargetGOC
| Components |
| --- |
| CCameraTargetGOC |
| CCameraTargetPlayerGOC |
| CGeneratedCameraTargetGOC |

## ITimerGOC
| Components |
| --- |
| CTimerGOC |
| CTimerSequenceGOC |

# Component Types
| Hash | Component |
| --- | --- |
| `749749F1` | [CEntityGOC](#centitygoc) |
| `4EC5FA3A` | CFakePlayerControlsGOC |
| `57153AA4` | CStaticCollisionGOC |
| `41956904` | [CRenderWorldGOC](#crenderworldgoc) |
| `B4361E7B` | [CActorCollisionGOC](#cactorcollisiongoc) |
| `2BE8BC19` | CLightStaticGOC |
| `9EE5541D` | CLightDynamicGOC |
| `CD098F70` | CEffectGOC |
| `8FE0BFC9` | CRelayGOC |
| `A7DB53C1` | CCounterGOC |
| `ADA85938` | CSeaLionGOC |
| `AAEBA313` | CWarusKingGOC |
| `05DD288E` | CSwitchGOC |
| `9E8A4940` | CTimerGOC |
| `D616EE8B` | CControllerActionGOC |
| `D898656D` | CWaypointGOC |
| `F0240D23` | CPathControlGOC |
| `4FE57689` | CCameraHintGOC |
| `97E65DDD` | CTouchableTriggerGOC |
| `1A4117AB` | CToucherGOC |
| `C49D730E` | CTriggerLogicGOC |
| `D47974E4` | CFiniteStateMachineGOC |
| `1349E5AC` | CCustomInterpolationGOC |
| `C1F64515` | CCameraTargetGOC |
| `DE522669` | CGeneratorGOC |
| `1383F6D6` | CGeneratorDeleterGOC |
| `2C4F2D31` | CSplineMotionGOC |
| `1223437C` | [CCreatureGOC](#ccreaturegoc) |
| `21C57D2B` | CDynamicActorCollisionGOC |
| `DF31EC16` | [CRenderGOC](#crendergoc) |
| `AE921C3B` | CPlayerGOC |
| `81A242A0` | CDirectionalIrradianceMapGOC |
| `BDE4AB05` | CTakeDamageGOC |
| `5453C979` | CMasterSlaveGOC |
| `07E3137F` | CTraceObjectGOC |
| `046FAD23` | CTimerSequenceGOC |
| `3175DF36` | CApplyDamageGOC |
| `65E2349B` | CRelayRandomGOC |
| `ABBCFC6A` | CRelayConditionalGOC |
| `EA30E0B1` | CSpawnPointGOC |
| `1FB9AF22` | CActorKeyframeGOC |
| `CB6D9ACE` | CPlayerProxyGOC |
| `6FB22081` | CBarrelCannonGOC |
| `F4567AD7` | CRumbleEffectGOC |
| `10EA9EC8` | CObjectFollowGOC |
| `481EA5AF` | CPickupGOC |
| `BC9A60AE` | CCameraManagerGOC |
| `DB38B3FB` | CGroundPoundDetectorGOC |
| `BE82DEF3` | CProjectileGOC |
| `43C0D52A` | CClingPathControlGOC |
| `B85D6790` | CColorModifierGOC |
| `021C14B0` | CExplosionGOC |
| `16702F15` | CReloadSetLoaderGOC |
| `660FC7C1` | CCheckpointGOC |
| `8C2CCFAC` | CPlayerRespawnGOC |
| `C0281AE7` | CImpulseDriverGOC |
| `D4538C9B` | CBouncerGOC |
| `06E89BE7` | CHealthGOC |
| `E0AFAF06` | CPlayerActionHintGOC |
| `1A90271D` | CGrabbableGOC |
| `3C23783B` | CGrabThrowGOC |
| `9373FEC0` | CRespawnGOC |
| `AF565E69` | CSwingRopeGOC |
| `C7B43DA6` | CActorInteractionGOC |
| `C9ED6454` | CWindWakerGOC |
| `78D8893A` | CCameraTargetPlayerGOC |
| `A86E6401` | CPoiObjectGOC |
| `FDD83489` | CSoundGOC |
| `CCAD4BD9` | CPerformanceGroupControllerGOC |
| `502506D6` | CTouchSetGOC |
| `88603CF7` | CMineCartProxyGOC |
| `E1E1C49C` | CWaterVolumeGOC |
| `6C5D597D` | CNearVisibleGOC |
| `3449A5DF` | CSwimmerGOC |
| `591D8F55` | CCharacterPrimitivesCollisionGOC |
| `90D8D3CE` | CRenderMethodResolverGOC |
| `BD4CFA2F` | CTriggerForceGOC |
| `3150D2F6` | CFuseBombGOC |
| `AF3A06F2` | CPathControlZiplineGOC |
| `D32870DF` | CPolarBearGOC |
| `2131C235` | CGroupSpawnGOC |
| `2751EBF2` | CAnimationGridControllerGOC |
| `18B96D29` | CTimerAnimationGridParamProviderGOC |
| `B9F9F04C` | CActionDetectorGOC |
| `343A47F7` | CCameraShakerGOC |
| `06159C2D` | CRespawnBalloonGOC |
| `7E6063C8` | CPlayerActorGOC |
| `91F22DCF` | CTippyGOC |
| `89F426F2` | CCinematicCameraShotGOC |
| `1EB2749F` | CConveyorModifierGOC |
| `73AECD92` | CFogVolumeGOC |
| `845E492A` | CRetronomeGOC |
| `23C5DFF4` | CWaterRenderVolumeGOC |
| `55F80CCE` | CCinematicSkipHandlerGOC |
| `AB5C5D7B` | CBonusRoomGOC |
| `3A3A6FAD` | CTireBounceGOC |
| `9D25FE2D` | CBeatUpHandlerGOC |
| `9FC07D01` | COwlGOC |
| `A42F7AB9` | CGrabbableGeneratorGOC |
| `F34EDD1F` | CInventoryItemGOC |
| `18C0AD0F` | CEndGameGOC |
| `EBE92100` | CRocketBarrelProxyGOC |
| `B7ADA3EC` | CBurningBranchGOC |
| `59AB515E` | CHotCoalsGOC |
| `E21D45CB` | CBarrelBalloonGOC |
| `6302BBB3` | CUVTransformGOC |
| `5FEF037B` | CBaboonGOC |
| `25899782` | CMusicDataGOC |
| `1AC8C8FD` | CMusicStateControllerGOC |
| `47A60DC3` | CMusicSystemTransportGOC |
| `5CF17BFE` | CAdapterManagerGOC |
| `CA08C6A4` | CWaterRenderDecalGOC |
| `7F6D1CBA` | CRelayAutoFireGOC |
| `3DAAF68B` | CBaboonManagerGOC |
| `D745DC42` | CGraphicalTransitionGOC |
| `0FA3899C` | CRetronomeDriverGOC |
| `57E54B9D` | CEndLevelGOC |
| `6780941E` | CSuperCombinedAbilityEmitterGOC |
| `B8B6A22E` | CSuperCombinedAbilityResponderGOC |
| `0AF8D63C` | CMapPlayerGOC |
| `8CB5BF7D` | CMapPathControlGOC |
| `EBE0DAEE` | CWaterCurrentVolumeGOC |
| `A7D1C922` | CCausticVolumeGOC |
| `35D8F3F0` | CPufferFishGOC |
| `BA796FEF` | CPlaylistGOC |
| `C2F2282A` | CWindWakerImpulserGOC |
| `E03DD39F` | CMapNodeGOC |
| `55AAB5F1` | CRambiCrateGOC |
| `24D9D323` | CAudioEffectGOC |
| `F7602744` | CDSPGOC |
| `160E9AF9` | CRoomSettingsGOC |
| `5746A908` | CDynamicActorControlGOC |
| `59276E0E` | CHUDAnchorGOC |
| `F442A668` | CTimeKeyframeGOC |
| `B6040870` | CRelayProbabilityGameModeGOC |
| `F3847DE3` | CFlyingPickupEffectGOC |
| `212BCDF5` | CSimpleShadowGOC |
| `655C5175` | CAudioBusControllerGOC |
| `F6751A5D` | CPlayerKeyframeGOC |
| `C04DAF13` | CBreathMonitorGOC |
| `4C7B9FC8` | CDirectionalIrradianceProbesGOC |
| `0BE7FC29` | CSurfaceControlGOC |
| `B6EC1A51` | CSimpleSoundGOC |
| `D2CAC9A5` | CLightGroupProxyGOC |
| `DFD2A23A` | CDialogPanelGOC |
| `BCCB1B30` | CMinecartPathManagerGOC |
| `D856F6B9` | CImpostorGOC |
| `BD040603` | CLevelDarkenerGOC |
| `A72A9926` | CRenderGroupGOC |
| `3258FD44` | CRenderToFlashGOC |
| `3ABCFF68` | CSkinSwapGOC |
| `C532AD25` | CScreenCaptureToFlashGOC |
| `B152AD59` | CPlayerSoundGOC |
| `BFF963D2` | CStreamedMovieGOC |
| `7DCAF170` | CBloomEffectGOC |
| `1243C3E3` | CProjectedSimpleShadowReceiverGOC |
| `5368FF52` | CShopDataGOC |
| `A04F0C68` | CShopInstanceGOC |
| `5B0C954B` | CUICameraSelectorGOC |
| `7CC0B7BF` | CSquawksGOC |
| `B177FA02` | CSquawksProxyGOC |
| `4C53A836` | CLoadUnitControllerGOC |
| `008E3AF5` | CFlashTextureSwapperGOC |
| `F5D80D1A` | CExtrasGOC |
| `BB449D71` | CExtrasTypeGOC |
| `A98F9015` | CExtrasCategoryGOC |
| `EE0D6FD4` | CDynamicLoadManagerGOC |
| `FDDB58A1` | CMapManagerProxyGOC |
| `A32E718F` | CAchievementGOC |
| `62913993` | CAudioBusMixerGOC |
| `ADCD416E` | CCreditsGOC |
| `A4E4FE1D` | CHUDFadeDetectorGOC |
| `AF9DEA76` | CProductionFrontEndProxyGOC |

## Loader Struct
| Type | Description |
| --- | --- |
| Uint16 | Number of fields |
| ... | Fields |

Each field is stored as follows:

| Type | Description |
| --- | --- |
| Uint32 | Field name (crc32) |
| Uint16 | Length of value |
| ... | Value |

## CEntityGOC
This component describes an entity in the game. An entity does nothing on its own. It must be linked to other components. An entity that wants to draw a model should be linked to a CRenderGOC for example.

| Type | Description |
| --- | --- |
| Bool | Active on construction |
| [CVector3f] | Position |
| [CVector3f] | Rotation |
| [CVector3f] | Scale |

The components that belong to this entity are linked to it with link id `COMP`.

## CActorCollisionGOC
This component controls actor collisions.

| Type | Description |
| --- | --- |
| [SLdrActorCollision](#sldractorcollision) | Info |

| Link ID | Description |
| --- | --- |
| `IL00` | [ITouchableGOC](#itouchablegoc) |

### SLdrActorCollision
| Field | Type | Description |
| --- | --- | --- |
| `0BE9C304` | Bool | field_0 |
| `CD4203BE` | Bool | field_1 |
| `688CEE18` | Bool | field_2 |
| `EF21A029` | Bool | field_3 |
| `FB4FCB5B` | [CObjectId] | field_4 |
| `53378048` | SLdrMaterialType | field_14 |
| `E1795FAA` | [CVector3f] | field_18 |
| `B59D9A19` | [CVector3f] | field_24 |
| `EFC31F5B` | SLdrPlatformRiderPhysicsOptions | field_30 |

## CCreatureGOC
This component describes an enemy.

| Type | Description |
| --- | --- |
| [SLdrCreature](#sldrcreature) | Info |

| Link ID | Description |
| --- | --- |
| `IL01` | CApplyDamageGOC |
| `IL02` | CTakeDamageGOC |
| `IL03` | CDynamicActorCollisionGOC |
| `IL04` | [ITouchableGOC](#itouchablegoc) |
| `IL09` | CGrabbableGOC |
| `IL10` | CActorInteractionGOC |
| `IL11` | CRespawnGOC |
| `IL16` | CSwimmerGOC |
| `IL18` | CAdapterManagerGOC |

### SLdrCreature
| Field | Type | Description |
| --- | --- | --- |
| `EA11A0B7` | [rstl::vector]&lt;[Property]&gt; | Modules |
| `20ACF7A5` | Bool | field_C |

## CRenderGOC
This component draws a static or animated model.

| Type | Description |
| --- | --- |
| [SLdrRender](#sldrrender) | Info |

### SLdrRender
| Field | Type | Description |
| --- | --- | --- |
| 0x948D7F67 | [Property] | Render method |
| 0x2B1317A0 | [SLdrModelLightingData] | Lighting data |

## CRenderWorldGOC
This component draws a world model.

| Type | Description |
| --- | --- |
| [SLdrRenderWorld](#sldrrenderworld) | Info |
| NBakedLighting::SDIMScriptData | DIM script data |

### SLdrRenderWorld
| Field | Type | Description |
| --- | --- | --- |
| `9339AFEE` | [CObjectId] | [WMDL](DKCTF-Model-Files) file id |
| `1A3BC4DB` | [SLdrModelLightingData] | Lighting data |
| `A1DCE201` | [SLdrRenderWorldFlags](#sldrrenderworldflags) | Flags |

### SLdrRenderWorldFlags
| Field | Type | Description |
| --- | --- | --- |
| `EDB6D296` | Bool | field_0 |
| `7602A14A` | Bool | field_1 |

[SLdrModelLightingData]: DKCTF-Ldr-Types#sldrmodellightingdata

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAssetHeader]: DKCTF-Types#cassetheader
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[CAABox]: DKCTF-Types#caabox
[CVector3f]: DKCTF-Types#cvector3f
[Property]: DKCTF-Script-Properties
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap