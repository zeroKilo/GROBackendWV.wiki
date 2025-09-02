# DO Join Response Message

| Type | Name |
|:-:|--|
| uint8 | [doMsgType](https://github.com/zeroKilo/GROBackendWV/wiki/DO#messages) (1) |
| bool | success |
| uint32 | clientStationID |
| uint32 | masterStationID |
| uint16 | count |
| list\<BootstrapStationURL> | bootstrapURLs |