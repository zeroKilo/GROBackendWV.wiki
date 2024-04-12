Custom RMC service for player leaderboards.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetLeaderboards](#1-GetLeaderboards) |
| 2 | [ReadLeaderBoardStatsNearPlayer](#2-ReadLeaderBoardStatsNearPlayer) |
| 3 | [ReadLeaderBoardStatsForPlayers](#3-ReadLeaderBoardStatsForPlayers) |
| 4 | [ReadLeaderBoardStatsForRank](#4-ReadLeaderBoardStatsForRank) |

# (1) GetLeaderboards

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Leaderboard](#GR5_Leaderboard)> | _LeaderboardsVector |

# (2) ReadLeaderBoardStatsNearPlayer

## Request

| Type | Name |
|------|------|
| Uint32 | _PlayerID |
| Uint32 | _NumRows |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadCriteria](#GR5_LeaderboardReadCriteria)> | _ReadCriteriaVector |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadResult](#GR5_LeaderboardReadResult)> | _ReadResultVector |

# (3) ReadLeaderBoardStatsForPlayers

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerIDList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadCriteria](#GR5_LeaderboardReadCriteria)> | _ReadCriteriaVector |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadResult](#GR5_LeaderboardReadResult)> | _ReadResultVector |

# (4) ReadLeaderBoardStatsForRank

## Request

| Type | Name |
|------|------|
| Uint32 | _StartingRank |
| Uint32 | _NumRows |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadCriteria](#GR5_LeaderboardReadCriteria)> | _ReadCriteriaVector |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardReadResult](#GR5_LeaderboardReadResult)> | _ReadResultVector |

# Types

## GR5_Leaderboard

| Type | Name |
|------|------|
| Uint32 | m_ID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_Name |
| Int32 | m_ClassID |
| Uint32 | m_OasisNameID |
| Uint32 | m_OasisDescriptionID |
| Uint32 | m_Flags |
| Uint32 | m_DesignerStatisticID |
| Uint32 | m_SortOrder |

## GR5_LeaderboardReadCriteria

| Type | Name |
|------|------|
| Uint32 | m_LeaderboardID |
| Uint32 | m_LeaderboardResetPeriodType |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | m_QueryStatisticIDVector |

## GR5_LeaderboardReadResult

| Type | Name |
|------|------|
| Uint32 | m_LeaderboardID |
| Uint32 | m_LeaderboardResetPeriodType |
| Uint32 | m_LeaderboardRowCount |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_LeaderboardRow](#GR5_LeaderboardRow)> | m_LeaderboardRowVector |

## GR5_LeaderboardRow

| Type | Name |
|------|------|
| Uint32 | m_PlayerID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_Name |
| Uint32 | m_AvatarPortraitID |
| Uint32 | m_Level |
| Uint32 | m_Rank |
| Uint32 | m_RankedValue |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Statistic](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Statistics-Service#gr5_statistic)> | m_StatisticsVector |