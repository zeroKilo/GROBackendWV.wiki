Custom RMC service for challenges (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [RequestChallengeDefinitions](#1-RequestChallengeDefinitions) |
| 2 | [EnterChallenge](#2-EnterChallenge) |
| 3 | [QuitChallenge](#3-QuitChallenge) |
| 4 | [ReportChallenge](#4-ReportChallenge) |
| 5 | [RequestRecords](#5-RequestRecords) |

# (1) RequestChallengeDefinitions

## Request
The last data object is the same as [ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata).

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[ProtoChallengeFilter](#ProtoChallengeFilter)> | filter |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata)> | props |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoChallengeDefinition](#ProtoChallengeDefinition)> | chalDefs |

# (2) EnterChallenge

## Request
The last data object is the same as [ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata).

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata)> | props |

## Response

Empty response.

# (3) QuitChallenge

## Request

| Type | Name |
|------|------|
| Uint32 | chalId |

## Response

Empty response.

# (4) ReportChallenge

## Request
The last data object is the same as [ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata).

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoEventData](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-RPNE-Service#protoeventdata)> | props |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoChallengeRecord](#ProtoChallengeRecord)> | challenges |

# (5) RequestRecords

## Request

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[ProtoChallengeFilter](#ProtoChallengeFilter)> | filter |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoChallengeRecord](#ProtoChallengeRecord)> | challenges |

# Types

## ProtoChallengeFilter

| Type | Name |
|------|------|
| [ResultRange](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#resultrange-structure) | range |

## ProtoChallengeDefinition

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |
| Uint32 | unkUint4 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr3 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr4 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoSetting](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-Core-Service#protosetting)> | props1 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoSetting](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-Core-Service#protosetting)> | props2 |
| Uint32 | unkUint5 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time3 |

## ProtoChallengeRecord

| Type | Name |
|------|------|
| Uint32 | unkStr1 |
| Uint32 | unkStr2 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time2 |
| Uint32 | unkStr3 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoSetting](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-Core-Service#protosetting)> | props |