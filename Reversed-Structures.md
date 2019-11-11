# Reversed Structures

## Quazal::PRUDPEndPoint
`

	struct Quazal::PRUDPEndPoint
	{
	  _BYTE gap0[4];
	  bool (__thiscall *IsConnecting)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *IsDisconnecting)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *IsFaulty)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *IsFaultyToDisconnect)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *IsFaultyDisconnecting)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *IsConnected)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *PeerIsConnected)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *PeerIsDisconnected)(Quazal::PRUDPEndPoint *);
	  bool (__thiscall *PeerHasLeft)(Quazal::PRUDPEndPoint *);
	  void (__thiscall *DisableKeepAlive)(Quazal::PRUDPEndPoint *);
	  void (__thiscall *SetKeepAliveTimeout)(Quazal::PRUDPEndPoint *, int a2);
	  void (__thiscall *SetMaxSilenceTime)(Quazal::PRUDPEndPoint *, int a2);
	  int (__thiscall *GetKeepAliveTimeout)(Quazal::PRUDPEndPoint *);
	  int (__thiscall *GetMaxSilenceTime)(Quazal::PRUDPEndPoint *);
	  int (__thiscall *GetLastReceivedTime)(Quazal::PRUDPEndPoint *);
	  void (__thiscall *SetPeerConnected)(Quazal::PRUDPEndPoint *);
	  void (__thiscall *SetPeerDisconnected)(Quazal::PRUDPEndPoint *);
	  int (__thiscall *GetConnectionState)(Quazal::PRUDPEndPoint *);
	  void (__thiscall *SetConnectionState)(Quazal::PRUDPEndPoint *, signed int);
	};`

## Quazal::Packet (Quazal::PacketIn, Quazal::PacketOut)
`

	struct Quazal::Packet
	{
	  _BYTE gap0[16];
	  unsigned __int8 m_oSourceVPort;
	  unsigned __int8 m_oDestinationVPort;
	  unsigned __int8 m_byPacketTypeFlags;
	  unsigned __int8 m_bySessionID;
	  unsigned __int32 m_uiSignature;
	  unsigned __int16 uiSeqId;
	  unsigned __int32 m_uiConnectionSignature;
	  unsigned __int8 m_byPartNumber;
	  Quazal::Buffer *pquazal::buffer24;
	};`