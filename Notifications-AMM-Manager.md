# Notifications AMM Manager
`Type : Subtype`
## 1002 : 1 - RDV_E_AMM_NOTIFICATION_SESSIONTAPPED
- param1 is session id
- param2 is unused
- paramString is gametype, given as integer (current playlist ID)
## 1002 : 2 - RDV_E_AMM_EVENT_SESSION_FOUND
- param1 is matchRequestID
- param2 is sessionID
- paramString can be either `amm.new.game` or `amm.hot.join`
## 1002 : 3 - CallGetSessionURLs
- param1 is sessionID
- param2 is teamID
- paramString is gametype
## 1002 : 4 - Unused
## 1002 : 5 - RDV_E_AMM_EVENT_PARTYLEADERTIMEDOUTSEARCH
- param1 is matchRequestID
- param2 is used
- paramString is used
## 1002 : 6 - GNNTE ClearProbes
- param1 is matchRequestID
- param2 is used
## 1002 : 7 - RDV_E_AMM_EVENT_PARTYLEADERLEFTSEARCH
- param1 is matchRequestID
- param2 is used
## 1002 : 8 - RDV_E_AMM_EVENT_PARTYLEADERTIMEDOUTSEARCH
- param1 is used
- param2 is sessionID
## 1002 : 9 - RDV_E_AMM_EVENT_SESSIONRESTARTDS
- param1 is used
- param2 is used
- paramString is used
## 1002 : 10 - STOP_THE_CLIENT
- param1 is used
- param2 is used
## 1002 : 11 - STOP_THE_SERVER
- param1 is used
- param2 is used
## 1002 : 12 - RDV_E_AMM_EVENT_MATCHMADE
- param1 is matchRequestID
- param2 is used
- paramString is used

Triggers `e_AMMEvent_MatchMade` handler in `AI_GameSessionModel::OnBusEvent` (AI.dll).