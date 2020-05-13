# DO Bundle Message
this is used for sending multiple DO messages at once
* `BYTE byType				//F for Bundle Message`

then for each message inside:
* `DWORD size`
* `BYTE[size] message`

at the end of the message DWORD 0 is expected, indicating the next message has no size