# Inventory Method 1

* [Request Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/Inventory-Method1#request-packet-structure)
* [Response Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/Inventory-Method1#response-packet-structure)
* [Example Packet Exchange](https://github.com/zeroKilo/GRPBackendWV/wiki/Inventory-Method1#example-packet-exchange)

## Request Packet Structure
`

        None, empty request`

## Response Packet Structure
`

        public List<TemplateItem> items = new List<TemplateItem>();`

## Example Packet Exchange
`

	13/11/2019 13:50:30 : [UDP Main] received : 3F 31 32 ED 78 56 34 12 10 00 00 0F 8E 44 DB 13 16 0C 50 05 A2 60 FD 2A 16 20 
	13/11/2019 13:50:30 : [UDP Main] received : UDPPacket {
		From         : VPort[port=15 type=OldRVSec]
		To           : VPort[port=01 type=OldRVSec]
		Flags        : [FLAG_RELIABLE][FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x12345678
		Sequence ID  : 0x0010
		Part Number  : 0x00
		PayLoad      : 09 00 00 00 E9 20 00 00 00 01 00 00 00 
		Checksum     : 0x20
	}

	13/11/2019 13:50:30 : [RMC] Handling packet...
	13/11/2019 13:50:30 : [RMC] Received packet :
	[RMC Packet : Proto = InventoryService CallID=32 MethodID=1]

	13/11/2019 13:50:30 : [RMC] send ACK packet
	13/11/2019 13:50:30 : [RMC] send : 31 3F 0A ED 01 00 27 7F 10 00 00 01 
	13/11/2019 13:50:30 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0010
		Part Number  : 0x00
		PayLoad      : 
		Checksum     : 0x01
	}

	13/11/2019 13:50:30 : [RMC] send response packet
	13/11/2019 13:50:30 : [RMC] send : 31 3F 22 ED 01 00 27 7F 11 00 00 0F 89 44 DB 13 96 2D 70 05 A2 61 FC AA 16 F2 B1 FF 56 E6 C0 
	13/11/2019 13:50:30 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0011
		Part Number  : 0x00
		PayLoad      : 0E 00 00 00 69 01 20 00 00 00 01 80 00 00 00 00 00 00 
		Checksum     : 0xC0
	}

	13/11/2019 13:50:30 : [RMC] Response Data Content : 
	[RMCPacketResponseInventoryService_Method1]`