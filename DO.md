# DO - Duplicated Object

DO protocol generally stays the same (minor changes in message IDs between old and new games possible) across all Quazal-built games.

* [Classes](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Classes)
* [Packet Format](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Packet-Format)

## Messages
* 0x00 = [JoinRequestMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Join-Request-Message)
* 0x01 = [JoinResponseMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Join-Response-Message)
* 0x02 = [UpdateMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Update-Message)
* 0x04 = [DeleteMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Delete-Message)
* 0x05 = [ActionMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Action-Message)
* 0x08 = [CallOutcomeMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Call-Outcome-Message)
* 0x0A = [RMCCallMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-RMCCallMessage)
* 0x0B = [RMCResponseMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-RMC-Response-Message)
* 0x0D = [FetchRequestMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Fetch-Request-Message)
* 0x0F = [BundleMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Bundle-Message)
* 0x11 = [MigrationMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Migration-Message)
* 0x12 = [CreateDuplicaMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Create-Duplica-Message)
* 0x13 = [CreateAndPromoteDuplicaMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Create-And-Promote-Duplica-Message)
* 0x14 = [GetParticipantsRequestMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Get-Participants-Request-Message)
* 0x15 = [GetParticipantsResponseMessage](https://github.com/zeroKilo/GROBackendWV/wiki/DO-Get-Participants-Response-Message)
* 0xFF = EOSMessage