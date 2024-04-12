Custom RMC service for PvE NPC configuration.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetAllPveArchetypes](#1-GetAllPveArchetypes) |

# (1) GetAllPveArchetypes

## Request

Empty request

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PveArchetype](#GR5_PveArchetype)> | _outPveArchetypeList |

# Types

## GR5_PveArchetype

| Type | Name |
|------|------|
| Uint32 | m_ArchetypeID |
| Uint32 | m_WeaponID |
| Float | m_InitialHealth |
| Float | m_InitialArmor |
| Int32 | m_BankNumber |
| Int32 | m_IndexInBank |
| Float | m_WpnDmgMultiplier |
| Float | m_WpnDispersionMultiplier |
| Float | m_WpnBloomMultiplier |
| Uint8 | m_WpnBurstCount |
| Float | m_WpnBurstDelay |