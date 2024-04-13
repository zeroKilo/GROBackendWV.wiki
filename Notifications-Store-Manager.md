# Notifications Store Manager
`Type : Subtype`

## 1022 : 1 - CompleteTransaction
- param1 is `itemId` (used for [transaction types](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Store-Service#transaction-type) 0, 1, 2, 4, 6)
- param2 is `transactionId`

Emits bus event `17:15` (`modelId:eventId`). Handled by:
- `AI_RDVTransactionModel`
- `AI_StorePage`

## 1022 : 2 - DeleteTransaction
- param1 is `transactionId`
- param2 is `transactionStatus`
- param3 is `transactionId`

Emits 2 bus events (`modelId:eventId`):
- `17:16`
- `17:17`