This page is taken from [Kinnay's wiki](https://github.com/Kinnay/NintendoClients/wiki/PRUDP-Protocol) and edited to match GRP.

PRUDP is a transport layer protocol on top of UDP whose aim is to reliably and securely send UDP packets. There are two versions of this protocol (V0 and V1), but these are pretty similar. The only difference lies in the way the packets are encoded. All values are encoded in little endian byte order. Only V0 is used in GRP.

# **V0 Format**
| Offset | Size | Description |
| -------- | -------- | -------- |
| 0x0 | 1 | Source |
| 0x1 | 1 | Destination |
| 0x2 | 2 | Type and flags |
| 0x4 | 1 | Session id |
| 0x5 | 4 | [Packet signature](#packet-signature) |
| 0x9 | 2 | Sequence id |
| 0xB |   | Packet-specific data |
|     |   | Payload |
|     | 1 | Checksum |

Packet-specific data:

| Only present if | Size | Description |
| -------- | -------- | -------- |
| Type is SYN or CONNECT | 4 | Connection signature |
| Type is DATA | 1 | Fragment id |
| Flags & FLAG_HAS_SIZE | 2 | Payload size |

## **Packet Signature**
The signature is the connection signature received during connection establishment.

## **Checksum**
The checksum is calculated over the whole packet, (todo, add example)

# **Protocol Description**
This section explains the concepts used by PRUDP and provides a more detailed description of the fields.
## **Basic operation**
When a client connects to a server, it sends a SYN packet. 
As soon as this packet is acknowledged by the server, it sends a CONNECT packet. 
When this packet has been acknowledged too, a connection has been made and the client and server can start sending DATA packets. 
If the client wants to close the connection, it sends a DISCONNECT packet. 
This packet is acknowledged three times by the server, presumably to ensure the client receives the ACK.

The following techniques are used to achieve reliability:
* A packet that has FLAG_NEED_ACK set must be acknowledged by the receiver. If the sender doesn't receive an acknowledgement after a certain amount of time it will resend the packet.
* A sequence id is sent along with a packet, so the receiver can reorder packets if necessary.
* To keep the connection alive, both client and server send PING packets to each other after a certain amount of time has passed.
## **Encryption**
All payloads are encrypted using RC4, with separate streams for client-to-server packets and server-to-client packets. The connection to the authentication server is encrypted using a default key that's always the same: CD&ML. The connection to the secure server is encrypted using the same default key used in the authentication server.
## **Compression**
Before they are encrypted, packets may be compressed with zlib. The compression ratio is prepended to the compressed payload as an additional byte. This is used to determine how much space is needed to decompress the payload. The compression ratio is the size of the uncompressed payload divided by the size of the compressed payload, rounded upwards. If the compression ratio is 0 the payload is not compressed.
## **Secure Server Connection**
If a client wants to connect to the secure server it must first request a ticket from the authentication server. The ticket contains the session key that's used in the secure server connection, among other information.

The payload of the CONNECT packet should be empty while connecting to the authentication server. While connecting to the secure server, the CONNECT packet should have the following payload:
### **Connection Request**
| Type | Description |
| -------- | -------- |
| [Buffer](https://github.com/Kinnay/NintendoClients/wiki/NEX-Common-Types#buffer) | Kerberos ticket data |
| [Buffer](https://github.com/Kinnay/NintendoClients/wiki/NEX-Common-Types#buffer) | Kerberos-encrypted request data |

Request data (encrypted with session key):

| Type | Description |
| -------- | -------- |
| [PID](https://github.com/Kinnay/NintendoClients/wiki/NEX-Common-Types#pid) | User pid |
| UInt32 | CID of secure server station url |
| UInt32 | Response check value |

### **Connection response**
The CONNECT acknowledgement packet contains a [buffer](https://github.com/Kinnay/NintendoClients/wiki/NEX-Common-Types#buffer) with the following data:

| Type | Description |
| -------- | -------- |
| UInt32 | Response check value + 1 |