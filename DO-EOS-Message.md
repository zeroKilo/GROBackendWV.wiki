# DO EOS Message
The message contains the station's ID (`handle & 0x3FFFFF`).

| Type | Name |
|:-:|--|
| uint8 | [doMsgType](https://github.com/zeroKilo/GROBackendWV/wiki/DO#messages) (255) |
| uint32 | stationID |