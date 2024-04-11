Custom RMC service for debug telemetry.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [DBGAMMClientInfo](#1-DBGAMMClientInfo) |

# (1) DBGAMMClientInfo

## Request

| Type | Name |
|------|------|
| Uint32 | playerId |
| Uint32 | playlistId |

## Response

See [AMMDBG Client Info](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-AMM-DBG-Telemetry-Client-Info) for the XML format of the response string.

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | dataString |
