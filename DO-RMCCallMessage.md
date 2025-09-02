# DO RMCCall Message

This message enables [DO RMC](https://github.com/zeroKilo/GROBackendWV/wiki/DO-RMC-Calls).

| Type | Name |
|:-:|--|
| uint8 | [doMsgType](https://github.com/zeroKilo/GROBackendWV/wiki/DO#messages) (10) |
| uint16 | callID |
| uint32 | flags |
| uint32 | sourceID |
| uint32 | docTargetObject |
| uint16 | docMethodID |
| double | elapsedTime* |

*Fields after `docMethodID` are optional and vary.
