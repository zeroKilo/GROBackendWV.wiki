# Overlord News

[Overlord News Service Protocol](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-News-Protocol-Service-Methods) is used to send news messages that end up in the news feed.

## Request

All the requests are sent using [method 1 (GetNews) of Overlord News Protocol](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Overlord-News-Protocol-Service-Methods)

### Get System News (news predicate 1)

System news use `Quazal::ProtoPredicateGameNews` predicate in the request:

    8A 13 // Overlord News Protocol
    52 00 00 00 // seq id
    01 00 00 00 // method id
    17 00 //string size
    50 72 6F 74 6F 50 72 65 64 69 63 61 74 65 47 61 6D 65 4E 65 77 73 00 // "ProtoPredicateGameNews"
    22 00 00 00 // ProtoPredicateGameNews outer size
    1E 00 00 00 // ProtoPredicateGameNews inner size
    15 00 // string size
    47 65 6E 65 72 61 6C 20 4C 69 76 65 20 43 68 61 6E 6E 65 6C 00 // "General Live Channel"
    05 00 // string size
    4C 69 76 65 00 // "Live"
    00 00 00 00 // news message count range from
    40 00 00 00 // news message count range to

### Get Persona News (news predicate 3)

Persona news uses `Quazal::PredicatePrincipalsNews` in the request:

    8A 13 // 0x138A - Overlord News Protocol
    53 00 00 00 // seq id
    01 00 00 00  // method id
    19 00 // string size
    50 72 6F 74 6F 50 72 65 64 69 63 61 74 65 50 72 69 6E 63 69 70 61 6C 73 00 // "ProtoPredicatePrincipals"
    0C 00 00 00 // ProtoPredicatePrincipals outer size
    08 00 00 00 // ProtoPredicatePrincipals inner size
    01 00 00 00 // ProtoPredicatePrincipals number of pids
    34 12 00 00 // ProtoPredicatePrincipals pid
    00 00 00 00 // news message count range from
    40 00 00 00 // news message count range to

### Get Friends News (news predicate 5)

Friends news are requested with `Quazal::PredicatePrincipalsNews` as well, the difference between Persona News request is that it can request multiple friends' news, so you can have more than one pid in the request:

    8A 13 // 0x138A - Overlord News Protocol
    54 00 00 00 // seq id
    01 00 00 00 // method id
    19 00 // string size
    50 72 6F 74 6F 50 72 65 64 69 63 61 74 65 50 72 69 6E 63 69 70 61 6C 73 00 // "ProtoPredicatePrincipals"
    10 00 00 00 // ProtoPredicatePrincipals outer size
    0C 00 00 00 // ProtoPredicatePrincipals inner size
    02 00 00 00 // ProtoPredicatePrincipals number of friend pids
    00 00 00 00 // ProtoPredicatePrincipals pid 1
    35 12 00 00 // ProtoPredicatePrincipals pid 2
    00 00 00 00 // news message count range from
    80 00 00 00 // news message count range to

## Response

`Quazal::NewsMessage`'s body string is in an XML data format, where the data is passed as attributes. The processing should take care of XML syntax elements like whitespace characters, comments, DOCTYPE tag etc., not tested yet though. A basic format is illustrated below:

```xml
<news> 
    <message 
        unkattr="unknownvalue"
        unkattrii="unknownvalue"
        type="73498"
        icon="11"
        oasis="73498"
        pid="4660"
        time="insert a 32-bit timestamp here"
        <!--Optional attributes dependent on a specific message-->
    />
    <!--Optional further messages-->
<news/>
```
Note that "type" attribute is factually used by the game as Oasis ID. The unknown attributes are necessary.

[see code](https://github.com/zeroKilo/GROBackendWV/blob/master/QuazalWV/RMC/OverlordNewsProtocolService/Response/RMCPacketResponseOverlordNewsProtocol_GetNews.cs)

### Possible System News Type Values

 - good question
 - 73498

### Possible Persona News Type Values

All are set with friend news oasis ids:

 - 73855
 - 73856
 - 73861
 - 73862
 - 73863

### Possible Friend News Type Values

 - 73499
 - 73500
 - 73501
 - 73502
 - 73503
 - 73504
 - 73505
 - 73506