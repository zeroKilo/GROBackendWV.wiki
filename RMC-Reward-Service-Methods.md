Custom RMC service for reward submission.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetRewards](#1-GetRewards) |
| 2 | [GetUserReward](#2-GetUserReward) |
| 3 | [RewardUser](#3-RewardUser) |

# (1) GetRewards

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Reward](#GR5_Reward)> | _outRewardList |

# (2) GetUserReward

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _outUserRewardList |

# (3) RewardUser

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _inRewardID |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_RewardUserResult](#GR5_RewardUserResult)> | _outResult |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_UserItem](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service#gr5_useritem)> | _InventoryVector |

# Types

## GR5_Reward

| Type | Name |
|------|------|
| Uint32 | mRewardID |
| Uint32 | mRewardItem |
| Uint8 | mRewardType |
| Uint8 | mIsUniqueReward |
| Uint32 | mAchievementID |
| Uint32 | mAchievementGroupID |
| Uint32 | mAchievementPoints |
| Uint32 | mClassID |
| Uint32 | mClassLevel |

## GR5_RewardUserResult

| Type | Name |
|------|------|
| Uint32 | mRewardID |
| Uint8 | mResult |
