# Overlord News

not much is known about these yet, only that its responsible for the news splash screen. 

## Request

sofar 2 types of Request has been observed:

`

	Offset(h) 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
	
	00000000  19 00 50 72 6F 74 6F 50 72 65 64 69 63 61 74 65  ..ProtoPredicate
	00000010  50 72 69 6E 63 69 70 61 6C 73 00 0C 00 00 00 08  Principals......
	00000020  00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 80  ...............€
	00000030  00 00 00                                         ...


	Offset(h) 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
	
	00000000  19 00 50 72 6F 74 6F 50 72 65 64 69 63 61 74 65  ..ProtoPredicate
	00000010  50 72 69 6E 63 69 70 61 6C 73 00 0C 00 00 00 08  Principals......
	00000020  00 00 00 01 00 00 00 34 12 00 00 00 00 00 00 40  .......4.......@
	00000030  00 00 00                                         ...`

- so it starts with a string (size is the 2 bytes before) `ProtoPredicatePrincipals`
- it seems to have a sub payload, so next comes its size as DWORD (12 here)
- inside the playerID is observed (0x1234)
- after that 2 more unknown DWORDs

`

	Offset(h) 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
	
	00000000  17 00 50 72 6F 74 6F 50 72 65 64 69 63 61 74 65  ..ProtoPredicate
	00000010  47 61 6D 65 4E 65 77 73 00 22 00 00 00 1E 00 00  GameNews."......
	00000020  00 15 00 47 65 6E 65 72 61 6C 20 4C 69 76 65 20  ...General Live 
	00000030  43 68 61 6E 6E 65 6C 00 05 00 4C 69 76 65 00 00  Channel...Live..
	00000040  00 00 00 40 00 00 00                             ...@...`

- this also starts with a string (size is the 2 bytes before) `ProtoPredicateGameNews`
- it seems to have a sub payload too, so next comes its size as DWORD (34 here)
- and another DWORD with the size of the rest of the payload
- after that 2 strings: `General Live Channel` and `Live`
- after that 2 more unknown DWORDs

## Response

[see code](https://github.com/zeroKilo/GROBackendWV/blob/master/GROBackendWV/RMC/OverlordNewsProtocol/Response/RMCPacketResponseOverlordNewsProtocol_Method1.cs)

### Possible News Type Values

 - 73498
 - 73499
 - 73500
 - 73503
 - 73504
 - 73505
 - 73501
 - 73502
 - 73506