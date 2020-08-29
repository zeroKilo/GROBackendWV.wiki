# Moods

	0x00 None
	0x01 Cool
	0x02 Instinct
	0x03 Precise
	0x04 Rush
	0x05 RushLow
	0x06 StandLow
	0x07 StandVeryLow
	0x08 CoverStand
	0x09 CoverCrouch
	0x0A CoverSit
	0x0B CoverCrouchPeekUp
	0x0C CoverSitPeekUp
	0x0D CoverStandPeekSide
	0x0E CoverCrouchPeekSide
	0x0F CoverSitPeekSide
	0x10 BlitzShield
	0x11 Crouch
	0x12 Prone
	0x13 ProneWalk
	0x14 Down
	0x15 KO
	0x16 Count

# eBipedGeomIndexes

	0x0 Head
	0x1 Torso
	0x2 Pelvis
	0x3 RightArm
	0x4 LeftArm
	0x5 ForeArmRight
	0x6 ForeArmLeft
	0x7 RightLeg
	0x8 LeftLeg
	0x9 CalfRight
	0xA CalfLeft
	0xB Trigger
	0xC Whistle
	0xD UpperTorso
	0xE AllBody
	0xF Count

# FireAction Command flags (0x36)

	0x0 EnableReload
	0x1 CancelReload
	0x2 ToggleAmmoBoost

# Cover Command flags (0x2B)

	0x0 SideSwap
	0x1 ToggleSide
	0x2 ExitCover
	0x3 StanceStand
	0x4 StanceCrouch
	0x5 StanceProne
	0x6 Enter360
	0x7 Exit360
	0x8 Count

# Move modes

	0 = eMoveModeStop
	1 = eMoveModeFree
	2 = eMoveModeCover
	3 = eMoveModeGoToPosition
	4 = eMoveModeCross
	5 = eMoveModeAnimControl
	6 = eMoveModeSlide
	7 = eMoveModeTeleport

# Actions

	0 cActionWalkPC
	1 cActionCoverWalkPC
	2 cActionCoverToggleSide
	3 cActionRush
	4 cActionRollPC
	5 cActionFire
	6 cActionMelee
	7 cActionCoverPeekSidePC
	8 cActionCoverPeekUpPC
	9 cActionSelectWeaponPC
	10 -
	11 cActionFall/cActionProneFalling
	12 -
	13 cActionDynamicJump
	14 cActionHighDynamicJump
	15 cActionStaticJump
	16 cActionEnterCoverPC
	17 cActionExitCoverPC
	18 cActionSlide
	19 -
	20 -
	21 cActionThrowGrenadePC
	22 -
	23 cActionChangeStance
	24 -
	25 -
	26 -
	27 cActionBlitzRush
	28 cActionPositionBlitzShield
	29 cActionCarryBlitzShield
	30 cActionKO
	31 -
	32 cActionCoverStance
	33 cActionCoverEnterExit360
	34 cActionStartStopADS
	35 cActionUsingADSPC
	36 cActionSwapSide

# Orders

	0x00 Aim
	0x01 Reload
	0x02 ReloadCancelUsingFire
	0x03 WeaponSwap
	0x04 Camo
	0x05 FallToKO
	0x06 RaiseFromKO
	0x07 KikooRoll
	0x08 GrenadeThrowLow
	0x09 GrenadeThrowHigh
	0x0A Bump
	0x0B Melee
	0x0C TakeOutBlitzShield
	0x0D PutBackBlitzShield
	0x0E StartupADS
	0x0F ShutdownADS
	0x10 UsingADS
	0x11 Order_ToFullSlide
	0x12 Order_Slide
	0x13 SlideToRosace
	0x14 HangIdle

# Action states

	1 Base Move
	2 Dead
	3 Cover
	4 Fall To Dead
	5 Game Over

# ADS Modes

	0x0 Walk
	0x1 Crouch
	0x2 Prone
	0x3 ProneMove
	0x4 Cover
	0x5 CoverCrouch
	0x6 CoverProne
	0x7 CoverCrouchPeekUp
	0x8 CoverPronePeekUp
	0x9 CoverPeek
	0xA CoverCrouchPeek
	0xB CoverPronePeek
	0xC CoverPeekAround
	0xD CoverCrouchPeekAround
	0xE CoverPronePeekAround