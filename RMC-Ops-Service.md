Custom RMC service for ops management.

The original method/data field names for this service are unavailable.

Only the request calls actually used by GRO had associated names, the rest is assumed based on type names and layouts.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [Unknown](#1-Unknown) |
| 2 | [Unknown](#2-Unknown) |
| 3 | [GetGeneralInfo](#3-GetGeneralInfo) |
| 4 | [GetPersonaInfoById](#4-GetPersonaInfoById) |
| 5 | [GetCharacterInfos](#5-GetCharacterInfos) |
| 6 | [GetAchievementInfos](#6-GetAchievementInfos) |
| 7 | [GetMissionInfos](#7-GetMissionInfos) |
| 8 | [SetAccountsEffectiveTime](#8-SetAccountsEffectiveTime) |
| 9 | [GetAccountsEffectiveTime](#9-GetAccountsEffectiveTime) |
| 10 | [Unknown](#10-Unknown) |
| 11 | [MuteChatChannel](#11-MuteChatChannel) |
| 12 | [GetChatChannelMutes](#12-GetChatChannelMutes) |
| 13 | [Unknown](#13-Unknown) |
| 14 | [GetInventory](#14-GetInventory) |
| 15 | [GetChatRoomDetails](#15-GetChatRoomDetails) |
| 16 | [Unknown](#16-Unknown) |
| 17 | [SetProtocolLogLevels](#17-SetProtocolLogLevels) |
| 18 | [GetProtocolLogLevels](#18-GetProtocolLogLevels) |
| 19 | [GetAllOperatorVariables](#19-GetAllOperatorVariables) |
| 20 | [Unknown](#20-Unknown) |
| 21 | [Unknown](#21-Unknown) |
| 22 | [Unknown](#22-Unknown) |
| 23 | [GetAllPriorityBroadcasts](#23-GetAllPriorityBroadcasts) |
| 24 | [SetPriorityBroadcasts](#24-SetPriorityBroadcasts) |
| 25 | [Unknown](#25-Unknown) |
| 26 | [Unknown](#26-Unknown) |

# (1) Unknown

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string)> | unkStrings |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[UnkOpsType1](#UnkOpsType1)> | unkType1List |

# (2) Unknown

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string)> | unkStrings |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[UnkOpsType1](#UnkOpsType1)> | unkType1List |

# (3) GetGeneralInfo

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |

## Response

| Type | Name |
|------|------|
| [GROPS_GeneralInfo](#GROPS_GeneralInfo) | generalInfo |

# (4) GetPersonaInfoById

## Request

| Type | Name |
|------|------|
| Uint32 | personaId |

## Response

| Type | Name |
|------|------|
|  |  |
| [GROPS_PersonaInfo](#GROPS_PersonaInfo) | personaInfo |

# (5) GetCharacterInfos

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_CharacterInfo](#GROPS_CharacterInfo)> | charInfos |

# (6) GetAchievementInfos

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_AchievementsInfo](#GROPS_AchievementsInfo)> | achievementInfos |

# (7) GetMissionInfos

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |
| Uint8 | unkByte |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_MissionInfo](#GROPS_MissionInfo)> | missionInfos |

# (8) SetAccountsEffectiveTime

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_AccountEffectiveTime](#GROPS_AccountEffectiveTime)> | accEffectiveTimeVec |

## Response

Empty response.

# (9) GetAccountsEffectiveTime

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | accIDs |

## Response

| Type | Name |
|------|------|
| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_AccountEffectiveTime](#GROPS_AccountEffectiveTime)> | accEffectiveTimeVec |

# (10) Unknown

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[UnkOpsType2](#UnkOpsType2)> | unkType2Vec |

## Response

Empty response.

# (11) MuteChatChannel

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_ChatMuteUser](#GROPS_ChatMuteUser)> | userMutes |

## Response

Empty response.

# (12) GetChatChannelMutes

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | chatUserIDs |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_ChatMuteUser](#GROPS_ChatMuteUser)> | userMutes |

# (13) Unknown

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |

# (14) GetInventory

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | unkIDs |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_UserItem](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#GR5_UserItem)> | userItems |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InventoryBag](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#gr5_inventorybag)> | inventoryBags |

# (15) GetChatRoomDetails

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_ChatRoomDetails](#GROPS_ChatRoomDetails)> | chatRoomDetailsVec |

# (16) Unknown

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | unkUints |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |

## Response

Empty response.

# (17) SetProtocolLogLevels

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_ProtocolLogLevel](#GROPS_ProtocolLogLevel)> | logLevels |

## Response

Empty response.

# (18) GetProtocolLogLevels

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GROPS_ProtocolLogLevel](#GROPS_ProtocolLogLevel)> | logLevels |

# (19) GetAllOperatorVariables

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_OperatorVariable](#GR5_OperatorVariable)> | opVars |

# (20) Unknown

## Request

Empty request.

## Response

Empty response.

# (21) Unknown

## Request

Empty request.

## Response

Empty response.

# (22) Unknown

## Request

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, Uint32> | unkMap |

## Response

Empty response.

# (23) GetAllPriorityBroadcasts

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PriorityBroadcast](#GR5_PriorityBroadcast)> | prioBroadcasts |

# (24) SetPriorityBroadcasts

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PriorityBroadcast](#GR5_PriorityBroadcast)> | unk |

## Response

Empty response.

# (25) Unknown

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[UnkOpsType3](#UnkOpsType3)> | unkType3Vec |

## Response

Empty response.

# (26) Unknown

## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| [UnkOpsType4](#UnkOpsType4) | unkType4 |

## Response

| Type | Name |
|------|------|
| Bool | result |

# Types

## GROPS_AccountEffectiveTime

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |

## GROPS_ChatMuteUser

| Type | Name |
|------|------|
| Uint32 | unk1 |
| Uint32 | unk2 |
| Uint32 | unk3 |
| Uint32 | unk4 |

## GR5_OperatorVariable

| Type | Name |
|------|------|
| Uint32 | m_Id |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_Value |

## GR5_PriorityBroadcast

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |

## UnkOpsType1

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint |

## GROPS_GeneralInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |

## GROPS_PersonaInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |
| Uint32 | unkUint4 |
| Uint32 | unkUint5 |
| Uint32 | unkUint6 |
| Uint32 | unkUint7 |

## GROPS_CharacterInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint3 |
| Uint32 | unkUint4 |
| Uint32 | unkUint5 |

## GROPS_AchievementsInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |

## GROPS_MissionInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint8 | unkByte |
| Uint32 | unkUint2 |

## UnkOpsType2

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint8 | unkByte |
| Uint32 | unkUint2 |

## GROPS_ChatRoomDetails

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint8 | unkByte1 |
| Uint8 | unkByte2 |
| Uint32 | unkUint2 |

## GROPS_ProtocolLogLevel

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint |

## UnkOpsType3

| Type | Name |
|------|------|
| Uint32 | unkUint |
| Uint8 | unkByte |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |

## UnkOpsType4

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr3 |
| Uint32 | unkUint |
| Float | unkFloat |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr4 |