Custom RMC service for premade matchmaking lobby management.

| Method ID | Method Name |
|-----------|-------------|
| 1 | [OnSignInCheckPartyStatus](#1-OnSignInCheckPartyStatus) |
| 2 | [InviteByID](#2-InviteByID) |
| 3 | [InviteByName](#3-InviteByName) |
| 4 | [GetInviteList](#4-GetInviteList) |
| 5 | [GetInviteeList](#5-GetInviteeList) |
| 6 | [AcceptPartyInvite](#6-AcceptPartyInvite) |
| 7 | [DeclinePartyInvite](#7-DeclinePartyInvite) |
| 8 | [CancelPartyInvite](#8-CancelPartyInvite) |
| 9 | [PromoteToLeader](#9-PromoteToLeader) |
| 10 | [GetPartyMemberList](#10-GetPartyMemberList) |
| 11 | [RemoveFromParty](#11-RemoveFromParty) |
| 12 | [LeaveParty](#12-LeaveParty) |
| 13 | [DisbandParty](#13-DisbandParty) |
| 14 | [GetInvite](#14-GetInvite) |
| 15 | [GetPartyDetails](#15-GetPartyDetails) |
| 16 | [GetPartyMember](#16-GetPartyMember) |
| 17 | [GetPartyMemberListForPlayers](#17-GetPartyMemberListForPlayers) |

# (1) OnSignInCheckPartyStatus

## Request

Empty request.


## Response

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[Gathering](https://github.com/kinnay/NintendoClients/wiki/Match-Making-Types#gathering-structure)> | _Party |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PartyMember](#GR5_PartyMember)> | _PartyMemberList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitee](#GR5_Invitee)> | _InviteeList |

# (2) InviteByID

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerIDs |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _InviteMessage |
| Uint32 | _MatchRequestId |
| Uint32 | _SessionId |
| Uint32 | _TeamId |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitee](#GR5_Invitee)> | _InviteeList |

# (3) InviteByName

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerNames |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | _InviteMessage |
| Uint32 | _MatchRequestId |
| Uint32 | _SessionId |
| Uint32 | _TeamId |

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitee](#GR5_Invitee)> | _InviteeList |

# (4) GetInviteList

## Request
Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitation](#GR5_Invitation)> | _InvitesList |

# (5) GetInviteeList

## Request
Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitee](#GR5_Invitee)> | _InviteesList |

# (6) AcceptPartyInvite

## Request

| Type | Name |
|------|------|
| Uint32 | _InviteID |
| Uint32 | _RequestId |
| Uint32 | _SessionId |
| Uint32 | _TeamId |

## Response

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[Gathering](https://github.com/kinnay/NintendoClients/wiki/Match-Making-Types#gathering-structure)> | _Party |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PartyMember](#GR5_PartyMember)> | _PartyMemberList |

# (7) DeclinePartyInvite

## Request

| Type | Name |
|------|------|
| Uint32 | _InviteID |

## Response

Empty response.

# (8) CancelPartyInvite

## Request

| Type | Name |
|------|------|
| Uint32 | _PlayerID |

## Response

Empty response.

# (9) PromoteToLeader

## Request

| Type | Name |
|------|------|
| Uint32 | _PlayerID |

## Response

Empty response.

# (10) GetPartyMemberList

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PartyMember](#GR5_PartyMember)> | _PartyMemberList |

# (11) RemoveFromParty

## Request

| Type | Name |
|------|------|
| Uint32 | _PlayerID |

## Response

Empty response.

# (12) LeaveParty

## Request

Empty request.

## Response

Empty response.

# (13) DisbandParty

## Request

Empty request.

## Response

Empty response.

# (14) GetInvite

## Request

| Type | Name |
|------|------|
| Uint32 | _PartyID |

## Response

| Type | Name |
|------|------|
| [GR5_Invitation](#GR5_Invitation) | _Invite |

# (15) GetPartyDetails

## Request

Empty request.

## Response

| Type | Name |
|------|------|
| [AnyDataHolder](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#anydataholder)<[Gathering](https://github.com/kinnay/NintendoClients/wiki/Match-Making-Types#gathering-structure)> | _Party |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_PartyMember](#GR5_PartyMember)> | _PartyMemberList |
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)<[GR5_Invitee](#GR5_Invitee)> | _InviteeList |

# (16) GetPartyMember

## Request

| Type | Name |
|------|------|
| Uint32 | _PlayerID |

## Response

| Type | Name |
|------|------|
| [GR5_PartyMember](#GR5_PartyMember) | _PartyMember |

# (17) GetPartyMemberListForPlayers

## Request

| Type | Name |
|------|------|
| [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\> | _PlayerIDVec |

## Response

| Type | Name |
|------|------|
| [Map](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#map)\<Uint32, [List](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#list)\<Uint32\>\> | _PartyMemberIdList |

# Types

## GR5_Invitee
Same as [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona).

## GR5_PartyMember
Same as [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona).

## GR5_Invitation

| Type | Name |
|------|------|
| [GR5_BasicPersona](https://github.com/zeroKilo/GROBackendWV/wiki/RMC-Friends-Service#gr5_basicpersona) | m_Inviter |
| Uint32 | m_PartyID |
| [String](https://github.com/kinnay/NintendoClients/wiki/NEX-Common-Types#string) | m_InviterMessage |