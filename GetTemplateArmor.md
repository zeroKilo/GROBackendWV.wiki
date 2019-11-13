# GetTemplateArmor

* [Request Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/RegisterEx#request-packet-structure)
* [Response Packet Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/RegisterEx#response-packet-structure)
* [Example Packet Exchange](https://github.com/zeroKilo/GRPBackendWV/wiki/RegisterEx#example-packet-exchange)

## Request Packet Structure
`

        None, empty request`

## Response Packet Structure
`

        public List<ArmorTier> tiers = new List<ArmorTier>();
        public List<ArmorInsert> inserts = new List<ArmorInsert>();
        public List<ArmorItem> items = new List<ArmorItem>();`

## Example Packet Exchange
`

	13/11/2019 13:50:34 : [UDP Main] received : 3F 31 32 ED 78 56 34 12 1C 00 00 0F 8E 44 DB 13 17 00 50 05 A2 60 FD 2A 16 21 
	13/11/2019 13:50:34 : [UDP Main] received : UDPPacket {
		From         : VPort[port=15 type=OldRVSec]
		To           : VPort[port=01 type=OldRVSec]
		Flags        : [FLAG_RELIABLE][FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x12345678
		Sequence ID  : 0x001C
		Part Number  : 0x00
		PayLoad      : 09 00 00 00 E8 2C 00 00 00 01 00 00 00 
		Checksum     : 0x21
	}

	13/11/2019 13:50:34 : [RMC] Handling packet...
	13/11/2019 13:50:34 : [RMC] Received packet :
	[RMC Packet : Proto = ArmorService CallID=44 MethodID=1]

	13/11/2019 13:50:34 : [RMC] send ACK packet
	13/11/2019 13:50:34 : [RMC] send : 31 3F 0A ED 01 00 27 7F 1C 00 00 0D 
	13/11/2019 13:50:34 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x001C
		Part Number  : 0x00
		PayLoad      : 
		Checksum     : 0x0D
	}

	13/11/2019 13:50:34 : [RMC] send response packet
	13/11/2019 13:50:34 : [RMC] send : 31 3F 22 ED 01 00 27 7F 1D 00 00 0F 91 44 DB 13 97 2D 7C 05 A2 61 FC AA 16 F2 B1 FF 56 E6 F5 97 56 A2 1C 5A EF B5 81 
	13/11/2019 13:50:34 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x001D
		Part Number  : 0x00
		PayLoad      : 16 00 00 00 68 01 2C 00 00 00 01 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
		Checksum     : 0x81
	}

	13/11/2019 13:50:34 : [RMC] Response Data Content : 
	[RMCPacketResponseArmorService_Method1]`