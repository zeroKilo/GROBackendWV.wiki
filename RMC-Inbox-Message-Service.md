A custom RMC service for inbox message management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [GetInboxMessageOasisIdDict](#1-GetInboxMessageOasisIdDict) |
| 2 | [GetRecentInboxMessages](#2-GetRecentInboxMessages) |
| 3 | [GetInboxMessagesBeforeMessageId](#3-GetInboxMessagesBeforeMessageId) |
| 4 | [GetInboxMessagesAfterMessageId](#4-GetInboxMessagesAfterMessageId) |
| 5 | [SendInboxMessage](#5-SendInboxMessage) |
| 6 | [DeleteInboxMessages](#6-DeleteInboxMessages) |
| 7 | [SetReadFlags](#7-SetReadFlags) |

# (1) GetInboxMessageOasisIdDict

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InboxMessageOasisId](#GR5_InboxMessageOasisId)> | oasisIds |

# (2) GetRecentInboxMessages

## Request

| Type | Name |
|------|------|
| Uint32 | messageCount |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InboxMessage](#GR5_InboxMessage)> | messages |

# (3) GetInboxMessagesBeforeMessageId

## Request

| Type | Name |
|------|------|
| Uint32 | messageId |
| Uint32 | messageCount |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InboxMessage](#GR5_InboxMessage)> | messages |

# (4) GetInboxMessagesAfterMessageId

## Request

| Type | Name |
|------|------|
| Uint32 | messageId |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_InboxMessage](#GR5_InboxMessage)> | messages |

# (5) SendInboxMessage

## Request

| Type | Name |
|------|------|
| Uint32 | receipient |
| Uint32 | messageType |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | messageParam |

## Response

Empty response.

# (6) DeleteInboxMessages

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | messageIdList |

## Response

Empty response.

# (7) SetReadFlags

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | messageIdList |
| Uint32 | flag |

## Response

Empty response.

# Types

## GR5_InboxMessageOasisId

| Type | Name |
|------|------|
| Uint32 | unk1 |
| Uint32 | unk2 |

## GR5_InboxMessage

`text` contains either a username or a comma-separated list of item IDs depending on the message type.

`senderID` is friend requester's PID for the friend request.

`isNew` should be set to 0 to indicate the message is new.

| Type | Name |
|------|------|
| Uint32 | id|
| Uint32 | unk |
| Uint32 | senderID |
| Uint32 | messageType |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | text|
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | date |
| Uint32 | isNew |