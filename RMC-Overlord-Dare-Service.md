Custom RMC service for dare management (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [RequestDareInfo](#1-RequestDareInfo) |
| 2 | [DeleteDare](#2-DeleteDare) |
| 3 | [PostDare](#3-PostDare) |

# (1) RequestDareInfo

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoDareInfo](#ProtoDareInfo)> | dareInfos |

# (2) DeleteDare

## Request

| Type | Name |
|------|------|
| Uint32 | dareId |

## Response

Empty response.

# (3) PostDare

## Request

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| Uint32 | unkUint3 |

## Response

Empty response.

# Types

## ProtoDareInfo

| Type | Name |
|------|------|
| Uint32 | unkUint1 |
| Uint32 | unkUint2 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | time |
| Uint32 | unkUint3 |
| Uint32 | unkUint4 |