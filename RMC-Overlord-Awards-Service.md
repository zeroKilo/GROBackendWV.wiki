Custom RMC service for cross-platform award management (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [UnlockAwardRdv](#1-UnlockAwardRdv) |
| 2 | [Unknown](#2-Unknown) |
| 3 | [UnlockAwardPlatform](#3-UnlockAwardPlatform) |
| 4 | [SyncAwards](#4-SyncAwards) |
| 5 | [RequestGroupDefinitions](#5-RequestGroupDefinitions) |
| 6 | [RequestDefinitions](#6-RequestDefinitions) |
| 7 | [RequestAwards](#7-RequestAwards) |

# (1) UnlockAwardRdv

## Request

| Type | Name |
|------|------|
| Uint32 | awardId |

## Response

Empty response.

# (2) Unknown

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | unkUints |

## Response

Empty response.

# (3) UnlockAwardPlatform

## Request

| Type | Name |
|------|------|
| Uint32 | awardId |

## Response

Empty response.

# (4) SyncAwards

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoAwardPlatform](#ProtoAwardPlatform)> | platforms |

## Response

Empty response.

# (5) RequestGroupDefinitions

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoGroupInfo](#ProtoGroupInfo)> | groupInfos |

# (6) RequestDefinitions

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | awardIds |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoAwardInfo](#ProtoAwardInfo)> | awardInfos |

# (7) RequestAwards

## Request

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[ProtoAwardsFilter](#ProtoAwardsFilter)> | filter |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | awardIds |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoAwardGranted](#ProtoAwardGranted)> | awards |

# Types

## ProtoAwardPlatform

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time |

## ProtoGroupInfo

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |

## ProtoAwardInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr3 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr4 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr5 |
| Uint32 | unkUint4 |

## ProtoAwardsFilter

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | pids |

## ProtoAwardGranted

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time2 |
| Uint32 | unkUint3 |