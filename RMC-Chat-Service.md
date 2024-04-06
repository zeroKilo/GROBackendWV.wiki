Custom RMC service for chat management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetChatRoomList](#1-GetChatRoomList) |
| 2 | [JoinChatRoom](#2-JoinChatRoom) |
| 3 | [JoinPlayerInChatRoom](#3-JoinPlayerInChatRoom) |
| 4 | [UpdateParticipantList](#4-UpdateParticipantList) |
| 5 | [JoinPublicChannel](#5-JoinPublicChannel) |
| 6 | [GetPrincipalID](#6-GetPrincipalID) |
| 7 | [SendMessageToRoom](#7-SendMessageToRoom) |
| 8 | [SendWhisperMessage](#8-SendWhisperMessage) |
| 9 | [SetCurrentCharacter](#9-SetCurrentCharacter) |
| 10 | [SetStatus](#10-SetStatus) |
| 11 | [GetPlayerStatuses](#11-GetPlayerStatuses) |
| 12 | [IgnorePlayer](#12-IgnorePlayer) |
| 13 | [UnignorePlayer](#13-UnignorePlayer) |
| 14 | [GetIgnoreList](#14-GetIgnoreList) |
| 15 | [NotifySender](#15-NotifySender) |
| 16 | [GetMutedChannel](#16-GetMutedChannel) |

# (1) GetChatRoomList

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (2) JoinChatRoom

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (3) JoinPlayerInChatRoom

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (4) UpdateParticipantList

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (5) JoinPublicChannel

## Request

| Type | Name |
|------|------|
| Uint32 | _languageId |
| Int32 | _roomNumber |

## Response

| Type | Name |
|------|------|
| [GR5_ChatRoom](#GR5_ChatRoom) | _chatRoom |

# (6) GetPrincipalID

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (7) SendMessageToRoom

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (8) SendWhisperMessage

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (9) SetCurrentCharacter

## Request

| Type | Name |
|------|------|
| Uint8 | _characterID |

## Response

Empty response.

# (10) SetStatus

## Request

| Type | Name |
|------|------|
| Uint8 | _playerStatus |

## Response

Empty response.

# (11) GetPlayerStatuses

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (12) IgnorePlayer

## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _playerName |

## Response

| Type | Name |
|------|------|
| [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona) | _playerID |

# (13) UnignorePlayer

## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _playerName |

## Response

| Type | Name |
|------|------|
| [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona) | _playerID |

# (14) GetIgnoreList

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona)> | _ignoreList |

# (15) NotifySender

## Request

| Type | Name |
|------|------|
| Uint32 | _playerID |
| Uint8 | _notification |
| Uint32 | _param |

## Response

Empty response.

# (16) GetMutedChannel

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_ChatChannelMute](#GR5_ChatChannelMute)> | _outMutedChannels |

# Types

## GR5_ChatRoom

Extends [Gathering](https://github.com/kinnay/NintendoClients/wiki/Match-Making-Types#gathering-structure).

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | ChatRoomName |
| Uint8 | ChatRoomType |
| Uint8  | ChatRoomLanguage |
| Uint8   | ChatRoomNumber |

## GR5_ChatChannelMute

| Type | Name |
|------|------|
| Uint32 | channel |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | reason |
| Uint32 | expiry |