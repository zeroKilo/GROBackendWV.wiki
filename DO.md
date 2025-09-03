# Duplicated Objects (DO)

The DO protocol generally stays the same (minor changes possible) across all Quazal-built games.

* [Classes](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Classes)
* [Packet format](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Packet-Format)

## Messages

| ID | Name |
|--|--|
| 0 | [JoinRequest](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Join-Request-Message) |
| 1 | [JoinResponse](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Join-Response-Message) |
| 2 | [Update](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Update-Message) |
| 4 | [Delete](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Delete-Message) |
| 5 | [Action](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Action-Message) |
| 8 | [CallOutcome](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Call-Outcome-Message) |
| 10 | [RMCCall](https://github.com/zeroKilo/GROBackendWV/wiki/DO-RMCCallMessage) |
| 11 | [RMCResponse](https://github.com/zeroKilo/GROBackendWV/wiki/DO-RMC-Response-Message) |
| 13 | [FetchRequest](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Fetch-Request-Message) |
| 15 | [Bundle](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Bundle-Message) |
| 17 | [Migration](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Migration-Message) |
| 18 | [CreateDuplica](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Create-Duplica-Message) |
| 19 | [CreateAndPromoteDuplica](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Create-And-Promote-Duplica-Message) |
| 20 | [GetParticipantsRequest](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Get-Participants-Request-Message) |
| 21 | [GetParticipantsResponse](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Get-Participants-Response-Message) |
| 255 | [EOS](https://github.com/zeroKilo/GROBackendWV/wiki/DO-EOS-Message) |
