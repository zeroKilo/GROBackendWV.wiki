Custom RMC service for chat filtering.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetWords](#1-GetWords) |

# (1) GetWords

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_ProfaneWord](#GR5_ProfaneWord)> | _outWords |

# Types

## GR5_ProfaneWord

| Type | Name |
|------|------|
| Uint32 | mId |
| Uint8 | mType |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | mWord |