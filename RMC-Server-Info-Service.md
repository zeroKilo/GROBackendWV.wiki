Custom RMC service for server time information.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [RequestServerInfo](#1-RequestServerInfo) |
| 2 | [GetServerLocalTime](#2-GetServerLocalTime) |
| 3 | [GetServerGMTime](#3-GetServerGMTime) |
| 4 | [GetServerTime](#4-GetServerTime) |
| 5 | [GetServerUTCTime](#5-GetServerUTCTime) |

# (1) RequestServerInfo

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [GR5_TimeInfo](#GR5_TimeInfo) | _localTime |
| [GR5_TimeInfo](#GR5_TimeInfo) | _gmTime |
| [GR5_TimeZoneInfo](#GR5_TimeZoneInfo) | _timeZone |

# (2) GetServerLocalTime

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [GR5_TimeInfo](#GR5_TimeInfo) | _time |

# (3) GetServerGMTime

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [GR5_TimeInfo](#GR5_TimeInfo) | _time |

# (4) GetServerTime

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [GR5_TimeInfo](#GR5_TimeInfo) | _localTime |
| [GR5_TimeInfo](#GR5_TimeInfo) | _gmTime |

# (5) GetServerUTCTime

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| Double | _utcTime |

# Types

## GR5_TimeInfo

| Type | Name |
|------|------|
| Uint32 | u32Year |
| Uint32 | u32Month |
| Uint32 | u32Day |
| Uint32 | u32Hour |
| Uint32 | u32Minute |
| Uint32 | u32Second |
| Uint32 | u32Weekday |
| Uint32 | u32Yearday |
| Int32 | i32DST |

## GR5_TimeZoneInfo

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | szTimeZone |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | szDstTimeZone |
| Int32 | i32DST |