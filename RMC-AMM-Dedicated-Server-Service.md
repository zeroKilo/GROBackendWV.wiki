Custom RMC server for dedicated server matchmaking event management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [AdvertizeSession](#1-AdvertizeSession) |
| 2 | [DestroySession](#2-DestroySession) |
| 3 | [BeginSession](#3-BeginSession) |
| 4 | [RestartSession](#4-RestartSession) |
| 5 | [EndSession](#5-EndSession) |
| 6 | [SessionParticipants](#6-SessionParticipants) |
| 7 | [SignalRestart](#7-SignalRestart) |
| 8 | [AddParticipantToSession](#8-AddParticipantToSession) |
| 9 | [RemoveParticipantFromSession](#9-RemoveParticipantFromSession) |
| 10 | [AddSlots](#10-AddSlots) |
| 11 | [ResetSlots](#11-ResetSlots) |
| 12 | [UpdateGhostRank](#12-UpdateGhostRank) |
| 13 | [GetIntelliRank](#13-GetIntelliRank) |
| 14 | [FetchSessionPlayerData](#14-FetchSessionPlayerData) |

# (1) AdvertizeSession

## Request

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[Gathering](https://github.com/kinnay/NintendoClients/wiki/Match-Making-Types#gathering-structure)> | gameSession |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | clusterId |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[StationURL](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#stationurl)> | lstUrls |
| Uint32 | gameType |

## Response

Empty response.

# (2) DestroySession

## Request
`gid` stands for gathering ID.

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

Empty response.

# (3) BeginSession

## Request
`gid` stands for gathering ID.

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

Empty response.

# (4) RestartSession

## Request
`gid` stands for gathering ID.

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

Empty response.

# (5) EndSession

## Request
`gid` stands for gathering ID.

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

Empty response.

# (6) SessionParticipants

## Request

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_GameSessionParticipant](#GR5_GameSessionParticipant)> | participantsList |

# (7) SignalRestart

## Request

| Type | Name |
|------|------|
| Uint32 | gid |

## Response

Empty response.

# (8) AddParticipantToSession

## Request

| Type | Name |
|------|------|
| Uint32 | gid |
| Uint32 | playerId |
| Uint32 | teamId |
| Uint32 | cgId |
| Uint32 | classId |

## Response

Empty response.

# (9) RemoveParticipantFromSession

## Request

| Type | Name |
|------|------|
| Uint32 | gid |
| Uint32 | playerId |
| Uint32 | cgId |

## Response

Empty response.

# (10) AddSlots

## Request

| Type | Name |
|------|------|
| Uint32 | sessionId |
| Uint32 | nodeType |
| Uint32 | gameType |
| Uint32 | remainingPlayers |
| Uint32 | averageSkill |

## Response

Empty response.

# (11) ResetSlots

## Request

| Type | Name |
|------|------|
| Uint32 | sessionId |

## Response

Empty response.

# (12) UpdateGhostRank

## Request

| Type | Name |
|------|------|
| Uint32 | matchID |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[SkillRatingTeamRank](#SkillRatingTeamRank)> | skillRatingTeamRanks |

## Response

Empty response.

# (13) GetIntelliRank

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | personaId |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Float\> | fMean |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Float\> | fDeviation |

# (14) FetchSessionPlayerData

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PersonaIDs |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _ClassIDs |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Loadout](#GR5_Loadout)> | _loadoutVector |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_CharacterSkillBlock](#GR5_CharacterSkillBlock)> | _skillVector |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_FlagPlayerAchievement](#GR5_FlagPlayerAchievement)> | _achievementVector |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Persona](#GR5_Persona)> | _personaVector |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _weaponMap |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Character](#GR5_Character)> | _CharacterProfiles |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _outPersonaMissionMap |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PlayerStatisticsBlock](#GR5_PlayerStatisticsBlock)> | lifetimeStatistics |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PlayerTimedStatisticsBlock](#GR5_PlayerTimedStatisticsBlock)> | timedStatistics |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PlayerInstancedStatisticsBlock](#GR5_PlayerInstancedStatisticsBlock)> | instancedStatistics |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_UserItem](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#gr5_useritem)> | _UserItemVector |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InventoryBag](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#GR5_InventoryBag)> | _InventoryBagVector |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaWeaponXP](#GR5_PersonaWeaponXP)> | _outWeaponProficiencies |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, Uint32> | _PartyIdMap |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaArmorTier](#GR5_PersonaArmorTier)> | _outPersonaArmorTiers |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaAbilityUpgrade](#GR5_PersonaAbilityUpgrade)> | _outPersonaAbilityUpgrades |

# Types

## GR5_GameSessionParticipant

| Type | Name |
|------|------|
| Uint32 | m_PId |
| Uint32 | m_CgId |
| Uint32 | m_SessionId |
| Uint32 | m_TeamId |
| Uint32 | m_Class |
| Uint32 | m_Level |
| Uint32 | m_GhostRank |
| Uint32 | m_Status |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | msz_KeyName |

## SkillRatingTeamRank

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[SkillRatingTeamParticipant](#SkillRatingTeamParticipant)> | m_participants |
| Uint32 | m_rank |

## SkillRatingTeamParticipant

| Type | Name |
|------|------|
| Uint32 | m_playerPID |
| Uint32 | m_partialPlayPercentage |
| Uint32 | m_partialUpdatePercentage |