# QPacket Format

* [Example Packet](https://github.com/zeroKilo/GRPBackendWV/wiki/QPacket-Format#example-packet)
* [VPort Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/QPacket-Format#vport-structure)
* [Packet Type Flags Byte Structure](https://github.com/zeroKilo/GRPBackendWV/wiki/QPacket-Format#packet-type-flags)

`

	QPacket {
		VPort	m_oSourceVPort;
		VPort	m_oDestinationVPort;
		byte	m_byPacketTypeFlags;
		byte	m_bySessionID;
		uint	m_uiSignature;
		ushort	uiSeqId;
		uint	m_uiConnectionSignature;
		byte	m_byPartNumber;
		ushort	payloadSize;
		byte[]	payload;
		byte	checkSum;
	}`

## Example Packet:

`3F 31 31 1F 78 56 34 12 01 00 01 00 26 7F 5E`
`	

	UDPPacket {
		From         : VPort[port=15 type=OldRVSec]
		To           : VPort[port=01 type=OldRVSec]
		Flags        : [FLAG_NEED_ACK]
		Type         : SYN
		Session ID   : 0x00
		Signature    : 0x00000000
		Sequence ID  : 0x0000
		Conn. Sig.   : 0x00000000
		PayLoad      : 
		Checksum     : 0x73
	}`

### VPort Structure
`	

	VPort {
		STREAMTYPE type;
		byte port;
	}`

VPort is a single byte that is split in upper nibble and lower nibble, the lower is the port (0-F) and the upper is a value of the following enum

* DO = 1
* RV = 2
* OldRVSec = 3
* SBMGMT = 4
* NAT = 5
* SessionDiscovery = 6
* NATEcho = 7
* Routing = 8
* Game = 9
* RVSecure = 10
* Relay = 11

### Packet Type Flags

This byte contains again 2 information. The upper 5 bits contain the flags and the lower 3 bits contain the packet type.

Possible Types:
* SYN = 0
* CONNECT = 1
* DATA = 2
* DISCONNECT = 3
* PING = 4

Possible Flags:
* FLAG_ACK = 1
* FLAG_RELIABLE = 2
* FLAG_NEED_ACK = 4
* FLAG_HAS_SIZE = 8