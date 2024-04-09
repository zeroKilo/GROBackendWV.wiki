# Avatar Service Methods
* 0x1 = GetAvatarDecoratorList (cached)
* 0x2 = GetAvatarPortraitList (cached)

Custom RMC service for player avatars.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetAvatarDecoratorList](#1-GetAvatarDecoratorList) |
| 2 | [GetAvatarPortraitList](#2-GetAvatarPortraitList) |

# (1) GetAvatarDecoratorList

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_AvatarDecorator](#GR5_AvatarDecorator)> | _outDecoratorList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _outDefaultDecoratorList |

# (2) GetAvatarPortraitList

## Request

| Type | Name |
|------|------|
|  |  |
|  |  |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_AvatarPortrait](#GR5_AvatarPortrait)> | _outPortraitList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _outDefaultPortraitList |

# Types

## GR5_AvatarDecorator

| Type | Name |
|------|------|
| Uint32 | mItemID |
| Uint32 | mDecoratorID |

## GR5_AvatarPortrait

| Type | Name |
|------|------|
| Uint32 | mItemID |
| Uint32 | mPortraitID |