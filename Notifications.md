# Notifications

[Notification Processor Locations](https://github.com/zeroKilo/GROBackendWV/wiki/Notification-Processor-Locations)

Notifications are send from the backend to the game via a rmc request packet, the payload for such a packet is structured as following:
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

## Notification Handlers

* [Achievements Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Achievements-Manager)
* [Avatar Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Avatar-Manager)
* [AMM Matchmaking](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-AMM-Manager)
* [Friends Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Friends-Manager)
* [Inbox Message Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Inbox-Message-Manager)
* [Inventory Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Inventory-Service)
* [Mission Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Mission-Manager)
* [Ops Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Ops-Manager)
* [Party Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Party-Manager)
* [Player Profile Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Player-Profile-Manager)
* [Reward Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Reward-Manager)
* [Store Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Store-Manager)
* [Unlock Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Unlock-Manager)
* [Weapon Proficiency Manager](https://github.com/zeroKilo/GROBackendWV/wiki/Notifications-Weapon-Proficiency-Manager)