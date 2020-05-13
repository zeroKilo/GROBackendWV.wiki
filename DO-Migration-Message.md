# DO Migration Message
* `BYTE byType //0x11 for MigrationMessage`
* `WORD callID`
* `DWORD sourceStation`
* `DWORD recipientStation`
* `DWORD targetStation`
* `BYTE unknown //should be 3`
* `DWORD count //should be 0, list of DWORDS`