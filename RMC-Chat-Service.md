Custom RMC service for chat management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetChatRoomList](#1-GetChatRoomList) |
| 2 | [JoinChatRoom](#2-JoinChatRoom) |
| 3 | [JoinPlayerInChatRoom](#3-JoinPlayerInChatRoom) |
| 4 | [GetParticipantList](#4-GetParticipantList) |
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
| Uint8 | roomType |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_ChatRoom](#GR5_ChatRoom)> | _lstChatRooms |

# (2) JoinChatRoom

## Request

| Type | Name |
|------|------|
| Uint32 | roomId |

## Response

Empty response.

# (3) JoinPlayerInChatRoom

## Request

| Type | Name |
|------|------|
| Uint32 | _playerID |

## Response

| Type | Name |
|------|------|
| [GR5_ChatRoom](#GR5_ChatRoom) | _chatRoom |
| Uint8 | _result |

# (4) GetParticipantList

## Request

| Type | Name |
|------|------|
| Uint32 | _roomID |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_ParticipantInfo](#GR5_ParticipantInfo)> | _lstParticipants |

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
Unused.
## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _principalName |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unk |

## Response

| Type | Name |
|------|------|
| Uint32 | _principalID |

# (7) SendMessageToRoom
This request seems to be handled by OSDK's Messaging Service.
## Request
N/A

## Response

N/A

# (8) SendWhisperMessage

## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _personaName |

## Response

| Type | Name |
|------|------|
| Uint32 | _personaID |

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
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _playerIDs |

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)\<Uint32,Uint32\> | _outPlayerStatuses |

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

## GR5_ParticipantInfo

Same as [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona).