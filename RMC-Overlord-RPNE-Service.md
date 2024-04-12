Custom RMC service for RPNE subscription/event management (Overlord integration).

| Method ID | Method Name |
|-----------|-------------|
| 1 | [SendEvent](#1-SendEvent) |
| 2 | [GetSubscriptions](#2-GetSubscriptions) |
| 3 | [SetSubscriptions](#3-SetSubscriptions) |
| 4 | [RequestInteractiveEvents](#4-RequestInteractiveEvents) |
| 5 | [UpdateInteractiveEvents](#5-UpdateInteractiveEvents) |

# (1) SendEvent

## Request

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoEventData](#ProtoEventData)> | eventData |

## Response

Empty response.

# (2) GetSubscriptions

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoSubscription](#ProtoSubscription)> | subs |

# (3) SetSubscriptions

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[ProtoSubscription](#ProtoSubscription)> | subs |

## Response

Empty response.

# (4) RequestInteractiveEvents

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[#ProtoEventContent](#ProtoEventContent)> | events |

# (5) UpdateInteractiveEvents

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[#ProtoEventContent](#ProtoEventContent)> | events |

## Response

Empty response.

# Types

## ProtoSubscriptionState

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| Uint32 | unkUint |
| Uint8 | unkByte |

## ProtoEventData
Type name assumed.

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| [Variant](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#variant) | variant |

## ProtoSubscription
Type name assumed.

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[#ProtoSubscriptionState](#ProtoSubscriptionState)> | subStates |

## ProtoEventContent

| Type | Name |
|------|------|
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr1 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr2 |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | unkStr3 |
| Uint32 | unkUint1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | date1 |
| [DateTime](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#datetime) | date2 |
| Uint32 | unkUint2 |