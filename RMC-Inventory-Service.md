* 0x1 = [GetTemplateItems](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetTemplateItems)
* 0x2 = GetAllBoosts (cached)
* 0x3 = GetAllConsumables (cached)
* 0x4 = [GetAllApplyItems](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetAllApplyItems) (cached)
* 0x5 = GetUserInventory
* 0x6 = GetUserInventoryByBagType
* 0x7 = GetUserInventoryByInventoryIds
* 0x8 = EquipLoadout
* 0x9 = SellUserItem
* 0xA = BuyBackUserItem
* 0xB = UpdateLobbyInventoryBag
* 0xC = ReduceInventoryDurability
* 0xD = ApplyItem
* 0xE = ExpireItems
* 0xF = RetrieveInventoryFromMailBag
* 0x10 = [GetAllDefaultLoadoutKits](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetAllDefaultLoadoutKits) (cached)
* 0x11 = EquipPlayerWithLoadoutKit
* 0x12 = GetPersonaInventoryWithAddOns
* 0x13 = RemoveSlotFromInventory

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetTemplateItems](#1-GetTemplateItems) |
| 2 | [GetAllBoosts](#2-GetAllBoosts) |
| 3 | [GetAllConsumables](#3-GetAllConsumables) |
| 4 | [GetAllApplyItems](#4-GetAllApplyItems) |
| 5 | [GetUserInventory](#5-GetUserInventory) |
| 6 | [GetUserInventoryByBagType](#6-GetUserInventoryByBagType) |
| 7 | [GetUserInventoryByInventoryIds](#7-GetUserInventoryByInventoryIds) |
| 8 | [EquipLoadout](#8-EquipLoadout) |
| 9 | [SellUserItem](#9-SellUserItem) |
| 10 | [BuyBackUserItem](#10-BuyBackUserItem) |
| 11 | [UpdateLobbyInventoryBag](#11-UpdateLobbyInventoryBag) |
| 12 | [ReduceInventoryDurability](#12-ReduceInventoryDurability) |
| 13 | [ApplyItem](#13-ApplyItem) |
| 14 | [ExpireItems](#14-ExpireItems) |
| 15 | [RetrieveInventoryFromMailBag](#15-RetrieveInventoryFromMailBag) |
| 16 | [GetAllDefaultLoadoutKits](#16-GetAllDefaultLoadoutKits) |
| 17 | [EquipPlayerWithLoadoutKit](#17-EquipPlayerWithLoadoutKit) |
| 18 | [GetPersonaInventoryWithAddOns](#18-GetPersonaInventoryWithAddOns) |
| 19 | [RemoveSlotFromInventory](#19-RemoveSlotFromInventory) |

# (1) GetTemplateItems

Example data is available [here](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetTemplateItems).

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_TemplateItem](#GR5_TemplateItem)> | _ItemList |

# (2) GetAllBoosts

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Boost](#GR5_Boost)> | _BoostList |

# (3) GetAllConsumables

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Consumable](#GR5_Consumable)> | _ConsumableList |

# (4) GetAllApplyItems

Example data is available [here](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetAllApplyItems).

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (5) GetUserInventory

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (6) GetUserInventoryByBagType

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (7) GetUserInventoryByInventoryIds

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (8) EquipLoadout

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (9) SellUserItem

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (10) BuyBackUserItem

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (11) UpdateLobbyInventoryBag

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (12) ReduceInventoryDurability

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (13) ApplyItem

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (14) ExpireItems

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (15) RetrieveInventoryFromMailBag

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (16) GetAllDefaultLoadoutKits

Example data is available [here](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-GetAllDefaultLoadoutKits).

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (17) EquipPlayerWithLoadoutKit

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (18) GetPersonaInventoryWithAddOns

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# (19) RemoveSlotFromInventory

## Request

| Type | Name |
|------|------|
|  |  |

## Response

| Type | Name |
|------|------|
|  |  |

# Types

## GR5_TemplateItem

| Type | Name |
|------|------|
| Uint32 | m_ItemID |
| Uint8 | m_ItemType |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_ItemName |
| Uint8 | m_DurabilityType |
| Uint8 | m_IsInInventory |
| Uint8 | m_IsSellable |
| Uint8 | m_IsLootable |
| Uint8 | m_IsRewardable |
| Uint8 | m_IsUnlockable |
| Uint32 | m_MaxItemInSlot |
| Uint32 | m_GearScore |
| Float | m_IGCValue |
| Uint32 | m_OasisName |
| Uint32 | m_OasisDesc |

## GR5_UserItem

| Type | Name |
|------|------|
| Uint32 | InventoryID |
| Uint32 | PersonaID |
| Uint8 | ItemType |
| Uint32 | ItemID |
| Uint32 | OasisName |
| Float | IGCPrice |
| Float | GRCashPrice |

## GR5_Boost

| Type | Name |
|------|------|
| Uint32 | m_ItemID |
| Uint32 | m_AssetKey |
| Uint32 | m_ModifierList |
| Uint32 | m_Type |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_Name |

## GR5_Consumable

| Type | Name |
|------|------|
| Uint32 | m_ItemID |
| Uint32 | m_AssetKey |
| Uint32 | m_Type |
| Uint32 | m_Value1 |
| Uint32 | m_Value2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_Name |