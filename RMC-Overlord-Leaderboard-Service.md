Custom RMC service for leaderboard reports (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [ReportStats](#1-ReportStats) |
| 2 | [ReportArbitratedStats](#2-ReportArbitratedStats) |
| 3 | [ReadBoard](#3-ReadBoard) |
| 4 | [GetProtoBoardResultValues](#4-GetProtoBoardResultValues) |

# (1) ReportStats

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoBoardReportValues](#ProtoBoardReportValues)> | reportValues |

## Response

Empty response.

# (2) ReportArbitratedStats

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoBoardReportValues](#ProtoBoardReportValues)> | reportValues |

## Response

Empty response.

# (3) ReadBoard

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | unkUints |
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<unknown> | unkData |

## Response

Empty response.

# (4) GetProtoBoardResultValues

## Request

Empty/unknown request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoBoardResultValues](#ProtoBoardResultValues)> | resultValues |

# Types

## ProtoBoardResultValues

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint3 |
| Uint32 | unkUint4 |
| Uint32 | unkUint5 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | date |
| Uint32 | unkUint6 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoProperty](#ProtoProperty)> | props |

## ProtoProperty

| Type | Name |
|------|------|
| Uint32 | unkUint |
| [Variant](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#variant) | variant |

## ProtoBoardReportValues

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoProperty](#ProtoProperty)> | props |