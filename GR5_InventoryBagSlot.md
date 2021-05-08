# Database associations

Inventory bag slots are associated with user items, keys are `slot.inventoryid` and `userItem.inventoryid`.

# Fields
* **InventoryID** (FK, see [GR5_UserItem](https://github.com/zeroKilo/GROBackendWV/wiki/GR5_UserItem))
* **SlotID** (see mapping)
* **Durability**

# Slot id mapping

    1 Main weapon 
    2 Pistol
    3 Explosive
    4 Boost
    5 -
    6 -
    7 Armor (required)
    8 Helmet (required)
    9 Ability
    10 Team Upgrade
