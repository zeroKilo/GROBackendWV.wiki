# AllApplyItems

* [Request Packet Structure](https://github.com/zeroKilo/GROBackendWV/wiki/AllApplyItems#request-packet-structure)
* [Response Packet Structure](https://github.com/zeroKilo/GROBackendWV/wiki/AllApplyItems#response-packet-structure)
* [Example Packet Exchange](https://github.com/zeroKilo/GROBackendWV/wiki/AllApplyItems#example-packet-exchange)

## Request Packet Structure
`

        None, empty request`

## Response Packet Structure
`

        public List<ApplyItem> items = new List<ApplyItem>();`

## Example Packet Exchange
`

	13/11/2019 13:50:32 : [UDP Main] received : 3F 31 32 ED 78 56 34 12 14 00 00 0F 8E 44 DB 13 16 08 50 05 A2 65 FD 2A 16 25 
	13/11/2019 13:50:32 : [UDP Main] received : UDPPacket {
		From         : VPort[port=15 type=OldRVSec]
		To           : VPort[port=01 type=OldRVSec]
		Flags        : [FLAG_RELIABLE][FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x12345678
		Sequence ID  : 0x0014
		Part Number  : 0x00
		PayLoad      : 09 00 00 00 E9 24 00 00 00 04 00 00 00 
		Checksum     : 0x25
	}

	13/11/2019 13:50:32 : [RMC] Handling packet...
	13/11/2019 13:50:32 : [RMC] Received packet :
	[RMC Packet : Proto = InventoryService CallID=36 MethodID=4]

	13/11/2019 13:50:32 : [RMC] send ACK packet
	13/11/2019 13:50:32 : [RMC] send : 31 3F 0A ED 01 00 27 7F 14 00 00 05 
	13/11/2019 13:50:32 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0014
		Part Number  : 0x00
		PayLoad      : 
		Checksum     : 0x05
	}

	13/11/2019 13:50:32 : [RMC] send response packet
	13/11/2019 13:50:32 : [RMC] send : 31 3F 22 ED 01 00 27 7F 15 00 00 0F 89 44 DB 13 96 2D 74 05 A2 61 F9 AA 16 F2 B1 FF 56 E6 C5 
	13/11/2019 13:50:32 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0015
		Part Number  : 0x00
		PayLoad      : 0E 00 00 00 69 01 24 00 00 00 04 80 00 00 00 00 00 00 
		Checksum     : 0xC5
	}

	13/11/2019 13:50:32 : [RMC] Response Data Content : 
	[RMCPacketResponseInventoryService_Method4]`