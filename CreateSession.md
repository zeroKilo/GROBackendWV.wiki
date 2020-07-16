This packet is sent to the secure server after [RegisterEx](https://github.com/zeroKilo/GROBackendWV/wiki/RegisterEx) and contains some sort of token

* [Request Packet Structure](https://github.com/zeroKilo/GROBackendWV/wiki/CreateSession#request-packet-structure)
* [Response Packet Structure](https://github.com/zeroKilo/GROBackendWV/wiki/CreateSession#response-packet-structure)
* [Example Packet Exchange](https://github.com/zeroKilo/GROBackendWV/wiki/CreateSession#example-packet-exchange)

## Request Packet Structure
`

        public string unk1;
        public string unk2;
        public string unk3;
        public uint unk4;`

## Response Packet Structure
`

        public uint unk1;
        public List<string> unk2 = new List<string>();`

## Example Packet Exchange
`

	13/11/2019 13:50:29 : [UDP Main] received : 3F 31 32 ED 78 56 34 12 05 00 00 0D FF D8 88 71 9F 4C 08 27 A8 45 E5 0B 8E 65 70 27 96 D4 2C 5F 8E 72 3E 9F 2F 81 02 AE 38 41 9A 76 7C 8F 40 D7 B5 87 
	13/11/2019 13:50:29 : [UDP Main] received : UDPPacket {
	From         : VPort[port=15 type=OldRVSec]
	To           : VPort[port=01 type=OldRVSec]
	Flags        : [FLAG_RELIABLE][FLAG_NEED_ACK]
	Type         : DATA
	Session ID   : 0xED
	Signature    : 0x12345678
	Sequence ID  : 0x0005
	Part Number  : 0x00
	PayLoad      : 22 00 00 00 A4 15 00 00 00 01 00 00 00 01 00 00 0D 00 33 30 39 63 32 33 31 38 64 30 35 64 00 01 00 00 48 00 00 00 
	Checksum     : 0x87
	}

	13/11/2019 13:50:29 : [RMC] Handling packet...
	13/11/2019 13:50:29 : [RMC] Received packet :
	[RMC Packet : Proto = Telemetry CallID=21 MethodID=1]
		[RMC Packet Request Telemetry_Method1]
			[Unknown 1 : ]
			[Unknown 2 : 309c2318d05d]
			[Unknown 3 : ]
			[Unknown 4 : 0x00000048]

	13/11/2019 13:50:29 : [RMC] send ACK packet
	13/11/2019 13:50:29 : [RMC] send : 31 3F 0A ED 01 00 27 7F 05 00 00 F6 
	13/11/2019 13:50:29 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0005
		Part Number  : 0x00
		PayLoad      : 
		Checksum     : 0xF6
	}

	13/11/2019 13:50:29 : [RMC] send response packet
	13/11/2019 13:50:29 : [RMC] send : 31 3F 22 ED 01 00 27 7F 06 00 00 0D FF D8 C8 71 9F 4C 00 64 B6 64 6F A6 1B FE C1 FF 56 ED E2 97 98 DF 
	13/11/2019 13:50:29 : [RMC] send : UDPPacket {
		From         : VPort[port=01 type=OldRVSec]
		To           : VPort[port=15 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : DATA
		Session ID   : 0xED
		Signature    : 0x7F270001
		Sequence ID  : 0x0006
		Part Number  : 0x00
		PayLoad      : 12 00 00 00 24 01 15 00 00 00 01 80 00 00 00 00 00 00 00 00 00 00 
		Checksum     : 0xDF
	}

	13/11/2019 13:50:29 : [RMC] Response Data Content : 
	[RMCPacketResponseTelemetry_Method1]`