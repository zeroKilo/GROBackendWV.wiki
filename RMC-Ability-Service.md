Custom RMC service for class abilities.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetTemplateAbilities](#1-GetTemplateAbilities) |
| 2 | [GetPersonaAbilityUpgrades](#2-GetPersonaAbilityUpgrades) |
| 3 | [SetPersonaAbilityUpgrades](#3-SetPersonaAbilityUpgrades) |

# (1) GetTemplateAbilities

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Ability](#GR5_Ability)> | _outTemplateAbilities |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_AbilityUpgrade](#GR5_AbilityUpgrade)> | _outTemplateAbilityUpgrades |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PassiveAbility](#GR5_PassiveAbility)> | _outTemplatePassiveAbilities |

# (2) GetPersonaAbilityUpgrades

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _inPersonaIDs |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaAbilityUpgrade](#GR5_PersonaAbilityUpgrade)> | _outPersonaAbilityUpgrades |

# (3) SetPersonaAbilityUpgrades

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PersonaAbilityUpgrade](#GR5_PersonaAbilityUpgrade)> | _inPersonaAbilityUpgrades |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InventoryBag](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#gr5_inventorybag)> | _RemoveBagList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InventoryBag](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#gr5_inventorybag)> | _InventoryBagList |

# Types

## GR5_Ability

| Type | Name |
|------|------|
| Uint32 | Id |
| Uint8 | SlotCount |
| Uint8 | ClassID |
| Uint8 | AbilityType |
| Uint32 | ModifierListId |

### AbilityType

| ID | Ability |
|------|------|
| 1 | Oracle |
| 2 | Cloak |
| 3 | Aegis |
| 4 | EMP |
| 5 | ADS |
| 6 | Blitz |

## GR5_AbilityUpgrade

| Type | Name |
|------|------|
| Uint32 | Id |
| Uint8 | AbilityUpgradeType |
| Uint8 | CompatibleAbilityType |
| Uint32 | ModifierListID |

## GR5_PassiveAbility

| Type | Name |
|------|------|
| Uint32 | Id |
| Uint8 | ClassID |
| Uint32 | ModifierListID |
| Uint32 | Type |
| Uint32 | AssetKey |

### Type

| ID | Ability |
|------|------|
| 0 | Ammo supplier |
| 1 | Energy supplier |
| 2 | Shot detection |
| 3 | Harden (armor boost) |
| 4 | Health regen |
| 5 | Movement detection |

## GR5_PersonaAbilityUpgrade

| Type | Name |
|------|------|
| Uint32 | AbilityId |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_AbilityUpgradeSlot](#GR5_AbilityUpgradeSlot)> | Upgrades |

## GR5_AbilityUpgradeSlot

| Type | Name |
|------|------|
| Uint32 | UpgradeID |
| Uint32 | Durability |
| Uint8 | SlotID |