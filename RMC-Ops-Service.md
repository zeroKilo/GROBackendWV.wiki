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
| 15 | [Unknown](#15-Unknown) |
| 16 | [Unknown](#16-Unknown) |
| 17 | [Unknown](#17-Unknown) |
| 18 | [Unknown](#18-Unknown) |
| 19 | [GetAllOperatorVariables](#19-GetAllOperatorVariables) |
| 20 | [Unknown](#20-Unknown) |
| 21 | [Unknown](#21-Unknown) |
| 22 | [Unknown](#22-Unknown) |
| 23 | [GetAllPriorityBroadcasts](#23-GetAllPriorityBroadcasts) |
| 24 | [Unknown](#24-Unknown) |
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

# (15) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (16) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (17) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (18) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (19) GetAllOperatorVariables

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_OperatorVariable](#GR5_OperatorVariable)> | opVars |

# (20) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (21) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (22) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (23) GetAllPriorityBroadcasts

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PriorityBroadcast](#GR5_PriorityBroadcast)> | prioBroadcasts |

# (24) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (25) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

# (26) Unknown

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |
|  |  |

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

## 

| Type | Name |
|------|------|
|  |  |
|  |  |