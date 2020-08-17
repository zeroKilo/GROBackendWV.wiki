
# Memory Layout


struct Command

{

_DWORD pVMT;

_DWORD dword4;

_DWORD cmdID;

_DWORD targetID;

Data optionalData;

};

# Command List

0x00	Invalid

0x01	HasHitATarget

0x02	ThrowGrenade

0x03	WillBeBump

0x04	MoveToPos

0x05	SetInvincible

0x06	EntityHeartBeat

0x07	Freeze

0x08	Teleport

0x09	DamageTaken

0x0A	DamageGivenFeedback

0x0B	PlayDead

0x0C	PlayerRefillAmmo

0x0D	PlayerRepAmmoInfo

0x0E	PowerButtonStateChangePC

0x0F	ForcePowerStatePC

0x10	PowerOverchargingStartedPC

0x11	PowerOverchargingStoppedPC

0x12	PowerOverchargedPC

0x13	PowerCoolingDownPC

0x14	BlackedOutPC

0x15	CreateBlackoutExplosion

0x16	EnemyDetectedWithHBS

0x17	SetADSFlags

0x18	SetADSConeAngle

0x19	SetADSExtraFOV

0x1A	CancelBlitz

0x1B	HeartBeat

0x1C	FallingDamage

0x1D	HasMissATarget

0x1E	UpdateHealth

0x1F	UpdateDefaultHealth

0x20	UpdateHealthState

0x21	BulletStartMarker

0x22	BulletEndMarker

0x23	ShowTotalDamage

0x24	Melee

0x25	PushbackEffect

0x26	LaserSightInfo

0x27	LaserWaypoint

0x28	Gesture

0x29	GestureAnimIdx

0x2A	GestureAnimIdxStanceIdx - sets player's stance (prone/crouch/standing)

0x2B	Cover

0x2C	CoverEnter

0x2D	CoverPeekSide

0x2E	CoverPeekUp

0x2F	AmmoLootAddedInServer

0x30	AmmoLootTakenConfirmedInServer

0x31	AmmoLootRemovedInMaster

0x32	ReloadInventory

0x33	AbstractPlayerChangeState

0x34	AbstractPlayerRequestSpawn

0x35	AbstractPlayerClientReady

0x36	FireAction

0x37	DecreaseAegisOwnerEnergy

0x38	Suicide

0x39	Kill

0x3A	BlitzShieldHit

0x3B	ReduceAmmoBoostClipByOne

0x3C	ToggleAmmoBoost

0x3D	CheatCommand

0x3E	Count

# Target List

0x00 All

0x01 Server

0x02 Master

0x03 Count
