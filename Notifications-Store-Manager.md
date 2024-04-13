# Notifications Store Manager
`Type : Subtype`

## 1022 : 1 - CompleteTransaction
- param1 is itemId (not always used depending on transaction type)
- param2 is transactionId

Emits bus event `17:15` (`modelId:eventId`). Handled by:
- `AI_RDVTransactionModel`
- `AI_StorePage`

## 1022 : 2 - Unknown
- param1 is busEventId
- param2 is used
- param3 is transactionId

Emits 2 bus events (`modelId:eventId`):
- `17:16`
- `17:17`