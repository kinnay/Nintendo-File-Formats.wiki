### Property Format
| Type | Description |
| --- | --- |
| Uint32 | [Type (crc32)](#property-table) |
| Uint16 | Length |
| ... | Data |

Most properties have their data stored in a [loader struct](DKCTF-Script-Components#loader-struct).

### Property Table
| Type | Property |
| --- | --- |
| `FD5CF041` | Circle |
| `1D8FDCE1` | Rectangle |
| `64E405E8` | MotionSplineControl |
| `2C408D6B` | EulerOrientationSplineControl |
| `39C3A3CB` | TargetOrientationSplineControl |
| `FFC90130` | AdoptSplineOrientationSplineControl |
| `288054B5` | AutoDestructTypeLandCounter |
| `2D42F6D2` | AutoDestructTypeTimer |
| `383736F8` | TargetingData |
| `B288914E` | BehaviorAutoDestructData |
| `AF2788C7` | BlinkAnimationData |
| `AB5E7A9D` | BehaviorBopJumpData |
| `864A23A5` | BehaviorBopJumpProceduralData |
| `A1F64818` | BehaviorHitReactionData |
| `296F94B7` | BehaviorFallData |
| `6D5FCBDD` | BehaviorFollowDynamicPathData |
| `BAFCD92D` | BehaviorFollowPathData |
| `0F27596C` | BehaviorSeaLionPainguinData |
| `AC8FAED6` | BehaviorSeaLionRingData |
| `226C8828` | BehaviorStunReactionData |
| `E429C269` | BehaviorHurlReactionData |
| `C9C184D3` | BehaviorContactReactionData |
| `60876DD4` | BehaviorKnockbackReactionData |
| `ABFD70AC` | BehaviorSpawnData |
| `B79B006C` | BehaviorWanderData |
| `02ADE7CF` | BehaviorWanderProceduralData |
| `565A5AC9` | CollisionData |
| `E588D266` | HealthData |
| `57BFAFD2` | BehaviorKnockbackStunReactionData |
| `05EAAA12` | MovementData |
| `C1CB7111` | CreatureRuleSetData |
| `96582863` | DamageTypeRuleSetData |
| `B21E82E4` | FSMData |
| `88C3A263` | SeaLionControllerData |
| `7B03BE87` | SeaLionRuleSetData |
| `FE4E1F23` | SplineTrackerData |
| `9A3BD099` | AnimationControllerData |
| `C31654A8` | AnimationGridDriverData |
| `C3C999C6` | MovementConfiguration |
| `ADA6B7DB` | RenderAnimatedModel |
| `13F5701A` | [RenderStaticModel](#crenderstaticmodel) |
| `B5F34BD6` | OffsetPositionBehaviorData |
| `F598B4B0` | PrimaryTargetTrackingBehaviorData |
| `26BE03FA` | RenderStaticModelArray |
| `A0460EC5` | TerrainAlignmentData |
| `6D77535C` | BopJumpSequenceTargetPlayer |
| `D3519979` | NormalBopJumpSequence |
| `07A96601` | RandomBopJumpSequence |
| `9B395543` | SidescrollerTrackingBehaviorData |
| `435C7F1C` | PIDConvergenceData |
| `FCE7C683` | ProportionalConvergenceData |
| `66596967` | SpringConvergenceData |
| `C538D36F` | VelocityConvergenceData |
| `BB84C366` | SimpleMotionBehaviorData |
| `198CB0A2` | ScaleSplineControl |
| `52245677` | HorizontalLeadPositionBehaviorData |
| `AF1299BD` | FrameGroundPositionBehaviorData |
| `775EA30A` | SidescrollPositionBehaviorData |
| `895340AC` | CameraTargetOrientationBehaviorData |
| `D9286FE9` | PathPositionBehaviorData |
| `80DA4F71` | AABoxShapeData |
| `6EDE23E6` | SphereShapeData |
| `53649072` | PlayerModuleControllerData |
| `0AD85D5E` | PlayerModuleCharacterMovementData |
| `CDE16E50` | PlayerModuleHealthData |
| `F467A1DE` | PlayerModuleSplineAdvancementData |
| `962B3C01` | PlayerModuleJumpData |
| `CADD5210` | PlayerModuleTerrainAlignmentData |
| `444E223D` | PlayerModuleMountData |
| `CA8EA08B` | PlayerModuleSlaveData |
| `F33110A4` | PlayerModuleTireData |
| `AED0EBD9` | PlayerModuleBarrelCannonData |
| `4111D77A` | PlayerModuleKnockbackData |
| `4EF61C34` | PlayerModuleJumpUpLedgeData |
| `75733E90` | PlayerModuleGroundPoundData |
| `5DBF3B02` | PlayerModuleRollData |
| `CF776D98` | PlayerModuleCrouchData |
| `B708DE94` | PlayerModuleAnimationData |
| `D830FA25` | PlayerModuleClingData |
| `4DD9BDC0` | PlayerModuleRocketBarrelData |
| `C18B8E7F` | PlayerModuleBasicMovementData |
| `20073581` | ProjectileMotionPhysics |
| `E888BD6D` | ProjectileMotionHomingMissile |
| `2DC4D32B` | ProjectileMotionSpline |
| `346ED8EF` | ProjectileMotionTargetedPhysics |
| `2BFBE0B6` | ProjectileMotionTargetedSpline |
| `0096A13B` | ProjectileMotionTerrainMovement |
| `FD6DE071` | ProjectileMotionWaypointFollower |
| `DA0EFBE3` | PlayerModulePeanutGunData |
| `D685F811` | PlayerModuleStalledDescentData |
| `21B01969` | BopJumpNormalJumpTypeData |
| `E8BDC1C0` | BopJumpPeriodicJumpTypeData |
| `DCF70286` | BopJumpReactiveJumpTypeData |
| `3D11A970` | BopJumpNoneDirectionalControlData |
| `0F4F1A72` | BopJumpPingPongDirectionalControlData |
| `1156A20B` | BopJumpRandomDirectionalControlData |
| `171D65C6` | BopJumpSeekPlayerDirectionalControlData |
| `F3C39F26` | PlayerModuleMineCartData |
| `F5B3C068` | FlyerMovementConfiguration |
| `7C11F87A` | DynamicPullbackBehaviorData |
| `F8C942CB` | PullbackMotionBehaviorData |
| `CDFF2FC1` | PlayerModuleMeleeData |
| `6BC66310` | PlayerModuleGrabData |
| `7903190B` | PlayerModuleTeleportData |
| `967C95E5` | PlayerModuleOffscreenIndicatorData |
| `035B57ED` | PlayerModuleSpecialContactDamageData |
| `57D3F424` | PlayerModuleActionHintData |
| `99350C3B` | XYZPositionSplineControl |
| `CEF3FCF1` | OBBoxShapeData |
| `67435036` | BehaviorFlipData |
| `7762AE26` | BehaviorGrabbedData |
| `9B0A3187` | ProjectileCollisionPrimitiveAABox |
| `3A83ACE2` | ProjectileCollisionPrimitiveModelBounds |
| `55F4331A` | ProjectileCollisionPrimitiveSphere |
| `3BD9445E` | ThrownLandingConfiguration |
| `CD9AB7CE` | PlayerModuleSwingData |
| `061B8FB8` | AdoptCameraStateBehaviorData |
| `FD88E4B4` | TargetSelector |
| `2D85F0CF` | BehaviorProjectileAttackData |
| `27BE9018` | BehaviorTargetedWanderData |
| `F380D4A8` | FrameTargetsPositionBehaviorData |
| `6375DDB0` | ProjectileAttackActionSequence |
| `BE429906` | ProjectileAttackActionSequenceRandom |
| `A16F825F` | ProjectileAttackActionFireProjectile |
| `3035B9D5` | ProjectileAttackActionPause |
| `FBD5A2D2` | ProjectileAttackWeightedAction |
| `395C01B3` | PlayerModuleSlideData |
| `0711F9C9` | PlayerModuleMultiKillRewardData |
| `0E3F140F` | PlayerModulePeriodicAdditiveAnimationData |
| `AF4DA930` | BehaviorLinearProjectileData |
| `5C2DCE7A` | CharacterPrimitivesData |
| `CE1E3F13` | TargetSelectorOffScreen |
| `9CEC0655` | PlayerModuleHeadTrackingData |
| `DAD45A03` | BehaviorChangePostureData |
| `E95B5297` | PlayerModuleSwimmingData |
| `D7FB24A7` | WeaponData |
| `26D83772` | VerticalLeadPositionBehaviorData |
| `3BB8618F` | PolarBearDelayedSlam |
| `D5F36803` | PolarBearIcyCharge |
| `2EF2CCB4` | PolarBearMegaLeap |
| `EBE25678` | PolarBearSlammerTime |
| `9567BB7D` | SeaLionBellyFlop |
| `C39C100A` | SeaLionBreach |
| `F8361C0C` | SeaLionHandStand |
| `C5ED45B3` | SeaLionLowRoller |
| `C1FBC4E4` | SeaLionSlipNFlip |
| `DA549D10` | SeaLionSlipNStop |
| `1F3F19DB` | SeaLionTossAttack |
| `42A3C71F` | SeaLionTurboSlide |
| `CBA8CF68` | SeaLionWheel |
| `B14AFFEA` | WarusKingAvalanche |
| `23A25963` | WarusKingBullCharge |
| `DD179C3F` | WarusKingIceStorm |
| `D944E256` | WarusKingIcyBlast |
| `AAB5288F` | WarusKingMegaQuake |
| `351309D1` | WarusKingRageStomp |
| `CB037320` | WarusKingRoyalRumble |
| `F2A13028` | WarusKingRoyalStomp |
| `5A17D1AE` | WarusKingSiegeHorn |
| `F5B5EA5B` | ActorActionPlaylistConditional |
| `F6715DBA` | ActorActionPlaylistSequential |
| `C289CE38` | PlayerModuleFlutterJumpData |
| `7A1B7177` | BehaviorFollowPathProceduralData |
| `3E8B1E74` | AnimationMovementConfiguration |
| `E6302896` | PlayerModuleZiplineData |
| `10125C1B` | FollowDynamicPathJump |
| `27158137` | FollowDynamicPathSpline |
| `B04DBF28` | DirectionalForceField |
| `6AD00A54` | ProgressiveForceField |
| `7D79DA81` | PlayerModuleRambiControllerData |
| `48A0CE9E` | BehaviorExplodeReactionData |
| `816AAB4A` | BehaviorSlaveControllerData |
| `BA667A7D` | FramingEnforcementBehaviorData |
| `6BCA7772` | BehaviorGridAttackData |
| `83E1C6BC` | BehaviorFollowSurfaceData |
| `4D4DA6D3` | PolarBearControllerData |
| `6F11FE10` | PlayerModuleSwimmingBreastStrokeData |
| `EDC8C9E5` | PlayerModuleSwimmingPropellerData |
| `FB9BEC8C` | PlayerModuleSwimmingJetBoostData |
| `5FCD8979` | BehaviorMeleeAttackData |
| `44A7D1AA` | OrientationPathBehaviorData |
| `086CB093` | BehaviorPolarBearDelayedSlamData |
| `4FCD32AB` | PlayerModuleSwimmingSpinData |
| `B8D845E8` | BehaviorPolarBearMegaLeapData |
| `F5BD278D` | AnimatedCameraBehaviorData |
| `EC84080B` | BehaviorSwimPathProceduralData |
| `B518A4A2` | PlayerModulePogoStickData |
| `30C95BCF` | TargetSelectorRaycast |
| `9B96C025` | BehaviorIceCubeData |
| `21168134` | BehaviorPolarBearCubeSlingData |
| `88AF7E8D` | PolarBearCubeSling |
| `02447210` | BehaviorKnockbackProceduralData |
| `B9DE571F` | BehaviorSwoopAttackData |
| `97C29C6C` | BehaviorSeekerData |
| `DB847D64` | BopJumpOnPlayerJumpedJumpTypeData |
| `BD507A04` | OwlControllerData |
| `51F13BD8` | OwlSwoop |
| `4E5CBC16` | OwlEggToss |
| `AC35B106` | OwlMegaEggToss |
| `06C46949` | OwlFeatherFan |
| `D115EFC2` | SurfaceFollowerMovementConfiguration |
| `95CD27B0` | BehaviorPolarBearIcyRoarData |
| `A59F9BF3` | PolarBearIcyRoar |
| `FD1C46D2` | StackData |
| `F193195D` | FollowerDriverData |
| `996ADDA9` | BehaviorPolarBearIcyChargeData |
| `6E042E77` | BehaviorDespawnData |
| `B30CA466` | AlternateDamageInfoData |
| `755342C6` | TargetSelectorLinked |
| `B41D8C82` | BehaviorSwimSurfaceData |
| `74EF81D9` | WarusKingControllerData |
| `E61EC703` | BehaviorPolarBearMegaSlamData |
| `89E1641B` | PolarBearMegaSlam |
| `229564E1` | PlayerModuleRiseFromTheGraveData |
| `BA393D16` | PositionAtTimeSplineControl |
| `D09B6EAE` | WaypointSpeedControl |
| `3EAEC1EC` | BaboonControllerData |
| `38F3119D` | TargetedWanderSplineLengthTargeting |
| `358C6A49` | TargetedWanderTargetSelectorTargeting |
| `FC55408A` | BaboonVineSwing |
| `6E8C7501` | BaboonMultiRoll |
| `97DB37A4` | OwlFeatherBlast |
| `3AC27231` | BehaviorBreachJumpData |
| `1B4CC816` | BehaviorVolumeTargetingData |
| `905F5667` | BehaviorTeleportData |
| `59EF0C61` | BaboonBombToss |
| `00577BA6` | OwlWindStorm |
| `E4189741` | OwlRockRoll |
| `ADB9DC50` | GenericActorSCAHandler |
| `270B7359` | PlayerModuleSuperCombinedAbilityData |
| `0B7108DA` | BaboonDropJump |
| `7962AED5` | PufferFishControllerData |
| `F79FB36B` | PufferFishExhale |
| `9DEAEBF8` | PufferFishInhale |
| `FF765539` | OwlFormation |
| `4DA620E0` | BehaviorStationaryData |
| `10847910` | PufferFishBounceAnimDriven |
| `1E7F244A` | PufferFishBounceSeekPlayer |
| `64599C00` | PufferFishSwimSeekPlayer |
| `922549B2` | BehaviorScriptedOneShotAnimationData |
| `389C33F5` | PlayerModuleSwimmingStaticSpinData |
| `96F675DB` | BaboonMultiSwing |
| `DE9DD46F` | PufferFishMegaRoll |
| `36442275` | CreatureSCAHandler |
| `3F9FB43B` | BaboonBombSwing |
| `6BF80D35` | BaboonRollJump |
| `6D97B328` | OwlBarrelSmash |
| `36A72920` | BehaviorGlideJumpData |
| `7F776039` | PufferFishWallSlam |
| `74F8410A` | TransformCameraHintBehaviorData |
| `18B4B4BA` | PlayerModuleShieldData |
| `1A23A873` | PlayerLedgeAvoidanceForce |
| `E44C0927` | BehaviorSecondaryProjectileAttackData |
| `982529A5` | GameSurfacePlane |
| `CD2EA58D` | PolarBearSummersaultSlam |
| `0C8FB845` | BehaviorPolarBearSummersaultSlamData |
| `F5828B90` | SurfaceInputBehaviorData |
| `B4F0A604` | DisplacementFromCameraDataInput |
| `EB849EE6` | DelayDecreaseCameraDataInput |
| `8633A644` | TargetBoundingBoxSizeCameraDataInput |
| `782D4103` | GameSurfaceTrapezoid |
| `6F0CA389` | PendulumJumpMomentumOverride |
| `44D912A5` | SplineMotionTimeJumpMomentumOverride |
| `B48588A6` | OwlEggDrop |
| `A9D05B27` | OwlDoubleMegaEgg |
| `772A651D` | PufferFishSwimCharge |
| `A6E3C129` | HurlPlayerForceField |
| `80ACB657` | AnimationGridDriverSeaLionToss |
| `8E6D260A` | PufferFishSpitObjects |
| `FE714AC1` | AnimGridDriverTrackObject |
| `87F050BC` | PlayerModuleGreenBalloonData |
| `244C1936` | RestrictPositionCameraBehaviorData |
| `E0368B3F` | SurfacePositionBehaviorData |
| `246FCDE4` | ProjectileMotionWaterCurrent |
| `D59638AF` | LoopedMotionBehaviorData |
| `1C8A8B6C` | ConstantSpeedSplineControl |
| `C79BA739` | ControllerCameraDataInput |
| `B9A3AE53` | GameSurfaceSphere |
| `332EAF7B` | FOVInputBehaviorData |
| `1F4760D7` | BarrelCannonOrientationControl |
| `EB22236C` | PolarBearRandomAction |
| `28C6D69A` | ResetDetectionCameraBehaviorData |
| `C2FCDC9B` | WarusKingSupportObjectMovementConfiguration |
| `91F17031` | RenderMethodGameMode |
| `62C17F60` | AiNonDamagingSCAHandler |

## CRenderStaticModel
| Type | Description |
| --- | --- |
| [SLdrRenderStaticModel](#sldrrenderstaticmodel) | Loader struct |
| NBakedLighting::SDIMScriptData | DIM script data |

### SLdrRenderStaticModel
| Field | Type | Description |
| --- | --- | --- |
| `E8BDC12B` | [CObjectId] | [CMDL](DKCTF-Model-Files) file id |
| `FE69F600` | [rstl::vector]&lt;SLdrMaterialDataOverride&gt; | field_10 |
| `BA315753` | SLdrDepthBiasOverride | field_1C |
| `C88CFE7C` | [SLdrRenderStaticModelFlags](#sldrrenderstaticmodelflags) | field_20 |
| `7721158B` | SLdrRenderStaticModelSort | field_28 |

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
| `E3E7FFC0` | Uint32 | [enum_10017e0c](#enum_10017e0c) |
| `9F0195E0` | Float | field_4 |

#### enum_10017e0c
| Hash | Value |
| --- | --- |
| `1D5F7C20` | 0 |
| `266701CD` | 1 |
| `CFFA68C3` | 2 |

[CFormDescriptor]: DKCTF-Types#cformdescriptor
[CChunkDescriptor]: DKCTF-Types#cchunkdescriptor
[CAssetHeader]: DKCTF-Types#cassetheader
[CFourCC]: DKCTF-Types#cfourcc
[CObjectId]: DKCTF-Types#cobjectid
[CGuid]: DKCTF-Types#cguid
[CAABox]: DKCTF-Types#caabox
[CVector3f]: DKCTF-Types#cvector3f
[Property]: #property-format
[rstl::vector]: DKCTF-Types#rstlvector
[rstl::string]: DKCTF-Types#rstlstring
[rstl::map]: DKCTF-Types#rstlmap