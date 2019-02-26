A level consists of components, each of which belongs to an entity (CEntityGOC). Most components have their attributes stored in a [loader struct](#loader-struct).

| Table of Contents |
| --- |
| [Interface Types](#interface-types) |
| [Component Types](#component-types) |

# Interface Types
Every component type belongs to an interface.

| Hash | Component |
| --- | --- |
| `F7251CB6` | [IPlayerGOC](#iplayergoc) |
| `6C4F0858` | [IPhysicsGOC](#iphysicsgoc) |
| `93A8D5FF` | [IActorGOC](#iactorgoc) |
| `AA305C31` | [IGameHintGOC](#igamehintgoc) |
| `9564C5D8` | [ITouchableGOC](#itouchablegoc) |
| `1F4A183F` | IAnimationGridparamProviderGOC |
| `4EC74F7D` | ICameraTargetGOC |
| `924E0834` | ITextPaneGOC |
| `6DEAFE0C` | ITimerGOC |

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

# Component Types
| Hash | Component |
| --- | --- |
| `749749F1` | [EntityGOC](#centitygoc) |
| `4EC5FA3A` | FakePlayerControlsGOC |
| `57153AA4` | StaticCollisionGOC |
| `41956904` | [RenderWorldGOC](#crenderworldgoc) |
| `B4361E7B` | [ActorCollisionGOC](#cactorcollisiongoc) |
| `2BE8BC19` | LightStaticGOC |
| `9EE5541D` | LightDynamicGOC |
| `CD098F70` | EffectGOC |
| `8FE0BFC9` | RelayGOC |
| `A7DB53C1` | CounterGOC |
| `ADA85938` | SeaLionGOC |
| `AAEBA313` | WarusKingGOC |
| `05DD288E` | SwitchGOC |
| `9E8A4940` | TimerGOC |
| `D616EE8B` | ControllerActionGOC |
| `D898656D` | WaypointGOC |
| `F0240D23` | PathControlGOC |
| `4FE57689` | CameraHintGOC |
| `97E65DDD` | TouchableTriggerGOC |
| `1A4117AB` | ToucherGOC |
| `C49D730E` | TriggerLogicGOC |
| `D47974E4` | FiniteStateMachineGOC |
| `1349E5AC` | CustomInterpolationGOC |
| `C1F64515` | CameraTargetGOC |
| `DE522669` | GeneratorGOC |
| `1383F6D6` | GeneratorDeleterGOC |
| `2C4F2D31` | SplineMotionGOC |
| `1223437C` | [CreatureGOC](#ccreaturegoc) |
| `21C57D2B` | DynamicActorCollisionGOC |
| `DF31EC16` | [RenderGOC](#crendergoc) |
| `AE921C3B` | PlayerGOC |
| `81A242A0` | DirectionalIrradianceMapGOC |
| `BDE4AB05` | TakeDamageGOC |
| `5453C979` | MasterSlaveGOC |
| `07E3137F` | TraceObjectGOC |
| `046FAD23` | TimerSequenceGOC |
| `3175DF36` | ApplyDamageGOC |
| `65E2349B` | RelayRandomGOC |
| `ABBCFC6A` | RelayConditionalGOC |
| `EA30E0B1` | SpawnPointGOC |
| `1FB9AF22` | ActorKeyframeGOC |
| `CB6D9ACE` | PlayerProxyGOC |
| `6FB22081` | BarrelCannonGOC |
| `F4567AD7` | RumbleEffectGOC |
| `10EA9EC8` | ObjectFollowGOC |
| `481EA5AF` | PickupGOC |
| `BC9A60AE` | CameraManagerGOC |
| `DB38B3FB` | GroundPoundDetectorGOC |
| `BE82DEF3` | ProjectileGOC |
| `43C0D52A` | ClingPathControlGOC |
| `B85D6790` | ColorModifierGOC |
| `021C14B0` | ExplosionGOC |
| `16702F15` | ReloadSetLoaderGOC |
| `660FC7C1` | CheckpointGOC |
| `8C2CCFAC` | PlayerRespawnGOC |
| `C0281AE7` | ImpulseDriverGOC |
| `D4538C9B` | BouncerGOC |
| `06E89BE7` | HealthGOC |
| `E0AFAF06` | PlayerActionHintGOC |
| `1A90271D` | GrabbableGOC |
| `3C23783B` | GrabThrowGOC |
| `9373FEC0` | RespawnGOC |
| `AF565E69` | SwingRopeGOC |
| `C7B43DA6` | ActorInteractionGOC |
| `C9ED6454` | WindWakerGOC |
| `78D8893A` | CameraTargetPlayerGOC |
| `A86E6401` | PoiObjectGOC |
| `FDD83489` | SoundGOC |
| `CCAD4BD9` | PerformanceGroupControllerGOC |
| `502506D6` | TouchSetGOC |
| `88603CF7` | MineCartProxyGOC |
| `E1E1C49C` | WaterVolumeGOC |
| `6C5D597D` | NearVisibleGOC |
| `3449A5DF` | SwimmerGOC |
| `591D8F55` | CharacterPrimitivesCollisionGOC |
| `90D8D3CE` | RenderMethodResolverGOC |
| `BD4CFA2F` | TriggerForceGOC |
| `3150D2F6` | FuseBombGOC |
| `AF3A06F2` | PathControlZiplineGOC |
| `D32870DF` | PolarBearGOC |
| `2131C235` | GroupSpawnGOC |
| `2751EBF2` | AnimationGridControllerGOC |
| `18B96D29` | TimerAnimationGridParamProviderGOC |
| `B9F9F04C` | ActionDetectorGOC |
| `343A47F7` | CameraShakerGOC |
| `06159C2D` | RespawnBalloonGOC |
| `7E6063C8` | PlayerActorGOC |
| `91F22DCF` | TippyGOC |
| `89F426F2` | CinematicCameraShotGOC |
| `1EB2749F` | ConveyorModifierGOC |
| `73AECD92` | FogVolumeGOC |
| `845E492A` | RetronomeGOC |
| `23C5DFF4` | WaterRenderVolumeGOC |
| `55F80CCE` | CinematicSkipHandlerGOC |
| `AB5C5D7B` | BonusRoomGOC |
| `3A3A6FAD` | TireBounceGOC |
| `9D25FE2D` | BeatUpHandlerGOC |
| `9FC07D01` | OwlGOC |
| `A42F7AB9` | GrabbableGeneratorGOC |
| `F34EDD1F` | InventoryItemGOC |
| `18C0AD0F` | EndGameGOC |
| `EBE92100` | RocketBarrelProxyGOC |
| `B7ADA3EC` | BurningBranchGOC |
| `59AB515E` | HotCoalsGOC |
| `E21D45CB` | BarrelBalloonGOC |
| `6302BBB3` | UVTransformGOC |
| `5FEF037B` | BaboonGOC |
| `25899782` | MusicDataGOC |
| `1AC8C8FD` | MusicStateControllerGOC |
| `47A60DC3` | MusicSystemTransportGOC |
| `5CF17BFE` | AdapterManagerGOC |
| `CA08C6A4` | WaterRenderDecalGOC |
| `7F6D1CBA` | RelayAutoFireGOC |
| `3DAAF68B` | BaboonManagerGOC |
| `D745DC42` | GraphicalTransitionGOC |
| `0FA3899C` | RetronomeDriverGOC |
| `57E54B9D` | EndLevelGOC |
| `6780941E` | SuperCombinedAbilityEmitterGOC |
| `B8B6A22E` | SuperCombinedAbilityResponderGOC |
| `0AF8D63C` | MapPlayerGOC |
| `8CB5BF7D` | MapPathControlGOC |
| `EBE0DAEE` | WaterCurrentVolumeGOC |
| `A7D1C922` | CausticVolumeGOC |
| `35D8F3F0` | PufferFishGOC |
| `BA796FEF` | PlaylistGOC |
| `C2F2282A` | WindWakerImpulserGOC |
| `E03DD39F` | MapNodeGOC |
| `55AAB5F1` | RambiCrateGOC |
| `24D9D323` | AudioEffectGOC |
| `F7602744` | DSPGOC |
| `160E9AF9` | RoomSettingsGOC |
| `5746A908` | DynamicActorControlGOC |
| `59276E0E` | HUDAnchorGOC |
| `F442A668` | TimeKeyframeGOC |
| `B6040870` | RelayProbabilityGameModeGOC |
| `F3847DE3` | FlyingPickupEffectGOC |
| `212BCDF5` | SimpleShadowGOC |
| `655C5175` | AudioBusControllerGOC |
| `F6751A5D` | PlayerKeyframeGOC |
| `C04DAF13` | BreathMonitorGOC |
| `4C7B9FC8` | DirectionalIrradianceProbesGOC |
| `0BE7FC29` | SurfaceControlGOC |
| `B6EC1A51` | SimpleSoundGOC |
| `D2CAC9A5` | LightGroupProxyGOC |
| `DFD2A23A` | DialogPanelGOC |
| `BCCB1B30` | MinecartPathManagerGOC |
| `D856F6B9` | ImpostorGOC |
| `BD040603` | LevelDarkenerGOC |
| `A72A9926` | RenderGroupGOC |
| `3258FD44` | RenderToFlashGOC |
| `3ABCFF68` | SkinSwapGOC |
| `C532AD25` | ScreenCaptureToFlashGOC |
| `B152AD59` | PlayerSoundGOC |
| `BFF963D2` | StreamedMovieGOC |
| `7DCAF170` | BloomEffectGOC |
| `1243C3E3` | ProjectedSimpleShadowReceiverGOC |
| `5368FF52` | ShopDataGOC |
| `A04F0C68` | ShopInstanceGOC |
| `5B0C954B` | UICameraSelectorGOC |
| `7CC0B7BF` | SquawksGOC |
| `B177FA02` | SquawksProxyGOC |
| `4C53A836` | LoadUnitControllerGOC |
| `008E3AF5` | FlashTextureSwapperGOC |
| `F5D80D1A` | ExtrasGOC |
| `BB449D71` | ExtrasTypeGOC |
| `A98F9015` | ExtrasCategoryGOC |
| `EE0D6FD4` | DynamicLoadManagerGOC |
| `FDDB58A1` | MapManagerProxyGOC |
| `A32E718F` | AchievementGOC |
| `62913993` | AudioBusMixerGOC |
| `ADCD416E` | CreditsGOC |
| `A4E4FE1D` | HUDFadeDetectorGOC |
| `AF9DEA76` | ProductionFrontEndProxyGOC |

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
| 0x2B1317A0 | SLdrModelLightingData | Lighting data |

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
| `1A3BC4DB` | SLdrModelLightingData | Lighting data |
| `A1DCE201` | [SLdrRenderWorldFlags](#sldrrenderworldflags) | Flags |

### SLdrRenderWorldFlags
| Field | Type | Description |
| --- | --- | --- |
| `EDB6D296` | Bool | field_0 |
| `7602A14A` | Bool | field_1 |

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