Custom RMC for news message management (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetNews](#1-GetNews) |

# (1) GetNews

## Request

`Predicate` type is one of:
- [ProtoPredicateGameNews](#ProtoPredicateGameNews)
- [ProtoPredicatePrincipals](#ProtoPredicatePrincipals)

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)\<Predicate\> | predicate |
| [Range](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#resultrange-structure) | range |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[NewsMessage](#NewsMessage)> | news |

# Types

## NewsMessage

See [NewsMessage format](https://github.com/zeroKilo/GROBackendWV/wiki/NewsMessage-format) for details on news message XML payloads.

| Type | Name |
|------|------|
| [NewsHeader](#NewsHeader) | m_header |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_body |

## NewsHeader

| Type | Name |
|------|------|
| Uint32 | m_ID |
| Uint32 | m_recipientID |
| Uint32 | m_recipientType |
| Uint32 | m_publisherPID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_publisherName |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | m_publicationTime |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | m_displayTime |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | m_expirationTime |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_title |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_link |

## ProtoPredicateGameNews

| Type | Name |
|------|------|
| Uint32 | nbPlayers |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | playerIDs |

## ProtoPredicatePrincipals

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | channelType |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | newsType |