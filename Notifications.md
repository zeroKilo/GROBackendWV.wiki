# Notifications

[Notification Processor Locations (ProcessNotificationEvents functions)](https://github.com/zeroKilo/GROBackendWV/wiki/Notification-Processor-Locations)

Notifications are send from the backend to the game via a rmc request packet. `ProcessNotificationEvents` functions send events to trigger models' interfaces. The payload for such a packet is structured as following:
* `DWORD Source`
* `DWORD Type`
* `DWORD Param1`
* `DWORD Param2`
* `char* ParamString`
* `DWORD Param3`

Note: `Type` is a combined field, the value is create as following: `type * 1000 + subtype`. 
The string parameter is stored as following: 
* `WORD size //including /0 terminator`
* `CHAR[] string; //including /0 terminator`

## Notification Types and Handlers


[Notifications](https://github.com/kinnay/NintendoClients/wiki/Notification-Protocol) are identified by the pair of `Type : Subtype`.

Similarly, [bus events](https://github.com/zeroKilo/GROBackendWV/wiki/RDV-Bus-Events) are identified with `modelId : eventId`.

* 4
  - [Party Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Party-Manager)
* 6
  - [Ops Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Ops-Manager)
* 1001 
     - Chat Manager
     - [Party Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Party-Manager)
* 1002
     - [AMM Matchmaking](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-AMM-Manager)
     - News Manager (empty)
* 1003
     - [Achievements Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Achievements-Manager)
* 1004
    - Chat Manager
* 1005
    - [Party Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Party-Manager)
    - [Player Profile Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Player-Profile-Manager)
    - [Friends Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Friends-Manager)
* 1006
    - [Friends Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Friends-Manager)
* 1007
    - [Unlock Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Unlock-Manager)
* 1009
    - [Avatar Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Avatar-Manager)
* 1010
    - [Reward Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Reward-Manager)
* 1011
    - [Inventory Manager](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Inventory-Service-Notifications)
* 1013
    - Armor Manager
* 1014
    - [Mission Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Mission-Manager)
* 1015
    - [Weapon Proficiency Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Weapon-Proficiency-Manager)
* 1016
    - [Ops Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Ops-Manager)
* 1018
    - Pve Archetype Manager (empty)
* 1019
    - [Inbox Message Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Inbox-Message-Manager)
* 1022
    - [Player Profile Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Player-Profile-Manager)
    - [Store Manager](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Store-Service-Notifications)