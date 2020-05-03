# Notification Types

Quick Ref:
* [Type 1002 - AMM Matchmaking](https://github.com/zeroKilo/GRPBackendWV/wiki/Notification-Types#type-1002---amm-matchmaking)
* [Type 1015 - Player Profile Manager](https://github.com/zeroKilo/GRPBackendWV/wiki/Notification-Types#type-1005---player-profile-manager)
* [Type 1011 - Inventory Manager](https://github.com/zeroKilo/GRPBackendWV/wiki/Notification-Types#type-1011---inventory-manager)
* [Type 1022 - Player Profile Manager (again)](https://github.com/zeroKilo/GRPBackendWV/wiki/Notification-Types#type-1022---player-profile-manager-again)


## Type 1002 - AMM Matchmaking
### Sub Type 1 - RDV_E_AMM_NOTIFICATION_SESSIONTAPPED
- param1 is used
- param2 is used
- paramString is gametype, given as integer
### Sub Type 2 - RDV_E_AMM_EVENT_SESSION_FOUND
- param1 is matchRequestID
- param2 is sessionID
- paramString can be either `amm.new.game` or `amm.hot.join`
### Sub Type 3 - CallGetSessionURLs
- param1 is sessionID
- param2 is used
- paramString is gametype, given as integer
### Sub Type 4 - Unused
### Sub Type 5 - RDV_E_AMM_EVENT_PARTYLEADERTIMEDOUTSEARCH
- param1 is matchRequestID
- param2 is used
- paramString is used
### Sub Type 6 - GNNTE ClearProbes
- param1 is matchRequestID
- param2 is used
### Sub Type 7 - RDV_E_AMM_EVENT_PARTYLEADERLEFTSEARCH
- param1 is matchRequestID
- param2 is used
### Sub Type 8 - RDV_E_AMM_EVENT_PARTYLEADERTIMEDOUTSEARCH
- param1 is used
- param2 is sessionID
### Sub Type 9 - Unknown
- param1 is used
- param2 is used
- paramString is used
### Sub Type 10 - STOP_THE_CLIENT
- param1 is used
- param2 is used
### Sub Type 11 - STOP_THE_SERVER
- param1 is used
- param2 is used
### Sub Type 12 - RDV_E_AMM_EVENT_MATCHMADE
- param1 is matchRequestID
- param2 is used
- paramString is used

## Type 1005 - Player Profile Manager
### Sub Type 2 - Unknown
- param1 is used
- param2 is used
- param3 is used
- paramString is used
### Sub Type 3 - Unknown
- param1 is used
- param2 is used
### Sub Type 4 - Unknown
- param1 is used
- param2 is used
- param3 is used
### Sub Type 5 - Unknown
- param1 is used
- param2 is used
- param3 is used
### Sub Type 6 - Unknown
- param1 is used
### Sub Type 7 - Unknown
- param1 is used
- param2 is used
### Sub Type 8 - Unknown
- param1 is used
- param2 is used
- paramString is used
### Sub Type 9 - Unknown
- param1 is used
- param2 is used

## Type 1011 - Inventory Manager
### Sub Type 1 - Unknown
- param1 is used
- param2 is used
### Sub Type 2 - Unknown
- param1 is used
- param2 is used
### Sub Type 3 - Unknown
- param1 is used
- param2 is used
- param3 is used
- paramString is used
### Sub Type 4 - Unknown
- param1 is used
- param2 is used
### Sub Type 5 - Unknown
- param1 is used
- param2 is used
- paramString is used

## Type 1022 - Player Profile Manager (again)
### Sub Type 3 - Unknown
- param1 is used
- param2 is used
- param3 is used
- paramString is used