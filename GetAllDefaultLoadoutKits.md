# GetAllDefaultLoadoutKits

* [Request Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/GetAllDefaultLoadoutKits#request-packet-structure)
* [Response Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/GetAllDefaultLoadoutKits#response-packet-structure)
* [Example Packet Exchange](https://github.com/zeroKilo/GRPBackendWV/wiki/GetAllDefaultLoadoutKits#example-packet-exchange)

## Request Packet Structure
`

        None, empty request`

## Response Packet Structure
`

        public List<LoadoutKit> kits = new List<LoadoutKit>();`

## Example Packet Exchange
`

	13/11/2019 13:50:32 : [UDP Main] received : 3F 31 32 ED 78 56 34 12 16 00 00 0F 8E 44 DB 13 16 0A 50 05 A2 71 FD 2A 16 35 
	13/11/2019 13:50:32 : [UDP Main] received : UDPPacket {
		From         : VPort[port=15 type=OldRVSec]
		To           : VPort[port=01 type=OldRVSec]
		Flags        : [FLAG_RELIABLE][FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x12345678
		Sequence ID  : 0x0016
		Part Number  : 0x00
		PayLoad      : 09 00 00 00 E9 26 00 00 00 10 00 00 00 
		Checksum     : 0x35
	}

	13/11/2019 13:50:32 : [RMC] Handling packet...
	13/11/2019 13:50:32 : [RMC] Received packet :
	[RMC Packet : Proto = InventoryService CallID=38 MethodID=16]

	13/11/2019 13:50:32 : [RMC] send ACK packet
	13/11/2019 13:50:32 : [RMC] send : 31 3F 0A ED 01 00 27 7F 16 00 00 07 
	13/11/2019 13:50:32 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0016
		Part Number  : 0x00
		PayLoad      : 
		Checksum     : 0x07
	}

	13/11/2019 13:50:32 : [RMC] send response packet
	13/11/2019 13:50:32 : [RMC] send : 31 3F 22 ED 01 00 27 7F 17 00 00 0F 89 44 DB 13 96 2D 76 05 A2 61 ED AA 16 F2 B1 FF 56 E6 BD 
	13/11/2019 13:50:32 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0017
		Part Number  : 0x00
		PayLoad      : 0E 00 00 00 69 01 26 00 00 00 10 80 00 00 00 00 00 00 
		Checksum     : 0xBD
	}

	13/11/2019 13:50:32 : [RMC] Response Data Content : 
	[RMCPacketResponseInventoryService_Method16]`