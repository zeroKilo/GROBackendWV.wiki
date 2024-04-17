Custom RMC service for weapon management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetUserWeaponByID](#1-GetUserWeaponByID) |
| 2 | [GetUserWeaponMaps](#2-GetUserWeaponMaps) |
| 3 | [GetTemplateWeaponMaps](#3-GetTemplateWeaponMaps) |
| 4 | [RemoveAttachments](#4-RemoveAttachments) |

# (1) GetUserWeaponByID

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _UserWeaponIDList |

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _outUserComponentLists |

# (2) GetUserWeaponMaps

## Request

| Type | Name |
|------|------|
| Uint32 | _playerID |

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _outUserComponentLists |

# (3) GetTemplateWeaponMaps

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [GR5_Weapon](#GR5_Weapon)> | _outTemplateWeaponList |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _outWeaponCompatibilityBridge |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>> | _outTemplateComponentLists |
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uin32, [GR5_Component](#GR5_Component)> | _outComponents |

# (4) RemoveAttachments

## Request

| Type | Name |
|------|------|
| Uint32 | _playerID |
| Uint32 | _inWeaponID |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _inComponentIDs |

## Response

Empty response.

# Types

## GR5_Weapon

| Type | Name |
|------|------|
| Uint32 | weaponID |
| Uint32 | classTypeID |
| Uint32 | weaponType |
| Uint32 | equippableClassTypeID |
| Uint32 | flags |

## GR5_Component

| Type | Name |
|------|------|
| Uint32 | componentID |
| Uint32 | componentKey |
| Uint8 | componentType |
| Uint32 | boneStructure |
| Uint32 | modifierListID |