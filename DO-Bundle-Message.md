# DO Bundle Message
Used for sending multiple DO messages at once. Each contained message has its own header (size followed by message ID).

| Type | Name |
|:-:|--|
| uint8 | [doMsgType](https://github.com/zeroKilo/GROBackendWV/wiki/DO#messages) (15) |
|  | messages |
| uint32 | endOfBundle (0) |