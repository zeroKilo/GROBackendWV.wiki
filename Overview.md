# Overview

## Order of Actions

### Login
1. the game starts by processing the [yeti.ini](https://github.com/zeroKilo/GRPBackendWV/wiki/Yeti.ini) to extract the HTTP address and they key used for the checksums
2. now it connects to the TCP/HTTP server and exchanges information about the authentication server via a [webrequest](https://github.com/zeroKilo/GRPBackendWV/wiki/TCP-Webrequests)
3. it uses the result to establish a [PRUDP](https://github.com/zeroKilo/GRPBackendWV/wiki/PRUDP-Quazal-NetZ) connection
4. over this it exchanges [DATA](https://github.com/zeroKilo/GRPBackendWV/wiki/DATA-Packet) packets to get the address of the secure server
5. it also request a [kerberos ticket](https://github.com/zeroKilo/GRPBackendWV/wiki/Kerberos-Ticket) for connecting to the secure server

### Entering Lobby
1. it now connects to the secure server with PRUDP again, this time the [CONNECT](https://github.com/zeroKilo/GRPBackendWV/wiki/CONNECT-Packet) QPacket has a payload and its the requested ticket 
2. todo

## Ports used
* Port 80 for HTTP 
* Port 21030 for Authentication/Redirector Server
* Port 21031 for Secure Server

## Layers of Protocols

![](https://i.imgur.com/zi4MDFs.png)