# DO RMC Broadcast Messages

these packets are send via DO RMC Call "Process Message"

## Packet Format

example: `0F 00 0D 00 0A 02 9C 00 00 00 00 03 00 12 34 56 78 00 00 00 00`

taken apart:
`

	0F 00           //size outer buffer
	+0D 00          //size inner buffer
	++0A            //type of message
	++02 9C         //message id
	+++00           //param type 0
	+++00 00 00 03  //dword param 0
	+++00           //param type 0
	+++12 34 56 78  //dword param 1`
## Message Type

[see NET_cl_Client::ProcessReceivedGenericMessage](https://pastebin.com/4sLsA3gr)


List at 148A580 in yeti:

* Info Request
* Client Info
* Client Disconnect
* Server Info
* Init Data
* Update Data
* Update Reliable Data
* Ping
* Pong
* Delete
* BroadCast Msg
* Owner changer

## Param Types 

[see NET_cl_Client::OnBroadcastMessage](https://pastebin.com/keg3T6PE)

## Registered Message IDs

* 0x0024
* 0x0096
* 0x0098 //cEntityManager::SendReplicatedData
* 0x0099 //cEntityManager::ReceiveReplicatedData
* 0x00A3 //MSG_ID_Net_AskForSynchronize
* 0x00A7
* 0x0226
* 0x025A
* 0x0266
* 0x0268
* 0x0269
* 0x026D
* 0x026E
* 0x0271 //InitEntityAndReplicate??? "Received object creation message from server"
* 0x0272 //MSG_Id_Net_Obj_Destroy
* 0x0273 //cObjectManager::RemoveStationEntities
* 0x0274 //cObjectManager::RemoveStationPlayers
* 0x0275
* 0x0276
* 0x0277
* 0x0278
* 0x027B //MSG_ID_NetRule_ChangeState
* 0x027F //MSG_ID_NetRule_OnGameEnd
* 0x028F
* 0x0296
* 0x029C //MSG_ID_NetRule_Synchronize
* 0x02A1
* 0x02A2
* 0x02BB
* 0x0324
* 0x0325
* 0x0328
* 0x0329 //MSG_ID_MotionSpeed
* 0x0384
* 0x0385
* 0x0386
* 0x0387
* 0x0388
* 0x0389
* 0x038B
* 0x038E
* 0x038F
* 0x0390