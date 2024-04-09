Client's request for server traffic information, used to estimate network activity for playlists. It is sent every 10 seconds to update the network info.

## Response

`string xmlBody;`

`xmlBody` is XML data stored in tag attributes, [processed exactly like a news response](https://github.com/zeroKilo/GROBackendWV/wiki/Overlord-News#response). The format follows:

```xml
<cdbg>
    <ammi 
    actp="1" 
    expq="2"
    scnt="3" 
    mapn="4" 
    idle="5"
    pque="6"
    hjcn="7"
    />
<cdbg/>
```
where:

`actp` (ACTive Players) = number of active players

`expq` (EXPiry Queue?) = 'ServerGet Timeout'

`scnt` (Session CouNT) = number of active sessions

`mapn` (MAP Number) = current map index (processed but unused)

`idle` (IDLE servers) = number of idle game servers

`pque` (Packets in QUEue) = number of requests (probably new.game/hot.join) queued

`hjcn` (Hot Join CouNt) = approximate (for 10 seconds) number of free join slots