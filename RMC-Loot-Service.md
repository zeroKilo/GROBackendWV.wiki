Custom RMC service for loot item management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetLootStatic](#1-GetLootStatic) |
| 2 | [SubmitLootRewards](#2-SubmitLootRewards) |
| 3 | [OpenLoot](#3-OpenLoot) |
| 4 | [GetLootPointQualityMap](#4-GetLootPointQualityMap) |
| 5 | [GetLootAssetKeyMap](#5-GetLootAssetKeyMap) |

# (1) GetLootStatic

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LootItem](#GR5_LootItem)> | _outLootItem |

# (2) SubmitLootRewards

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaLootRewards](#GR5_PersonaLootRewards)> | _lootRewards |

## Response

Empty response.

# (3) OpenLoot

## Request

| Type | Name |
|------|------|
| Uint32 | _lootInventoryId |

## Response

| Type | Name |
|------|------|
| Uint32 | _outLootItems |

# (4) GetLootPointQualityMap

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, Uint32> | _outLootPointQualityMap |

# (5) GetLootAssetKeyMap

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)<Uint32, Uint32> | _outLootAssetKeyMap |

# Types

## GR5_LootItem

| Type | Name |
|------|------|
| Uint32 | mID |
| Uint32 | mLootID |
| Uint32 | mLootItemSku |
| Uint32 | mPercentage |

## GR5_PersonaLootRewards

| Type | Name |
|------|------|
| Uint32 | mPersonaId |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_NewLootReward](#GR5_NewLootReward)> | mLootRewards |

## GR5_NewLootReward

| Type | Name |
|------|------|
| Uint32 | mLootType |
| Uint32 | mLootQuality |
| Uint32 | mLootCount |