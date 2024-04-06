Custom RMC service for friend management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [AddFriendByID](#1-AddFriendByID) |
| 2 | [AddFriendByName](#2-AddFriendByName) |
| 3 | [MoveFriendToGroup](#3-MoveFriendToGroup) |
| 4 | [RemoveFriend](#4-RemoveFriend) |
| 5 | [GetFriendsList](#5-GetFriendsList) |

# (1) AddFriendByID

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (2) AddFriendByName

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (3) MoveFriendToGroup

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerIDVector |
| Uint8 | _GroupID |

## Response

Empty response.

# (4) RemoveFriend

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerIDVector |

## Response

Empty response.

# (5) GetFriendsList

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| <[GR5_FriendData](#GR5_FriendData)> | friends |

# Types

## GR5_FriendData

| Type | Name |
|------|------|
| [GR5_BasicPersona](#GR5_BasicPersona) | m_Person |
| Uint8 | m_Group |

## GR5_BasicPersona

| Type | Name |
|------|------|
| Uint32 | PersonaID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | PersonaName |
| Uint8 | PersonaStatus |
| Uint32 | AvatarPortraitID |
| Uint32 | AvatarDecoratorID |
| Uint32 | AvatarBackgroundColor |
| Uint8 | CurrentCharacterID |
| Uint8 | CurrentCharacterLevel |