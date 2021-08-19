# Location of Packet Processor for different Protocols

## RMC Response Processors


	000A = O 10147F40 AuthenticationServiceClient
	000B = O 10142730 SecureConnectionClient
	0010 =            MatchMakingClient
    0011 = O 101E4A20 SiegeClient
    0012 = O 1012D2F0 HealthClient
	0013 = O 1013F560 MonitoringClient
 	0014 = O 10228EF0 FriendsClient
	0015 = O 102233C0 MatchMakingBasicProtocol
    0017 = O 10210E20 MessagingClient
	0018 = O 101FBEB0 PersistentStoreClient
	001B = O 1020AF80 MessageDeliveryClient
         = O 1020DF40 MessageDeliveryServer
    001C = O 103BC4D0 SettingsClient
	001D = O 10196ED0 UbiAccountManagementClient
    001E = O 103ACF30 GeoLocalizationClient
    001F = O 10202DC0 NewsClient
    0022 = O 10129DF0 NotificationClient
         = O 10123300 RemoteLogDeviceClient
	0023 = O 101F9320 PrivilegesClient
 	0024 = O 101B4AC0 TelemetryServiceClient
         = O 101A2180 TrackingClient 
	0027 = O 102239B0 LocalizationClient
	002A = O 103BABA0 GameSessionClient
	002C = O 101B84B0 SubAccountManagementClient
	002D = O 103AA250 IP2LocationClient
	002E = O 103AA160 IP2LocationAdminClient
    002F = O 10182CB0 UbiFriendsClient
	0030 = O 101C0370 SkillRatingClient
	0031 = O 1017FA80 UplayWinClient
	0032 = O 10222770 MatchMakingExtendedProtocol
	0033 = O 101AE200 TitleStorageClient
    0035 = O 1011E5F0 UserStorageClient
    0036 = O 1011F0F0 UserStorageAdminClient
	0037 = O 102392F0 PlayerStatsClient
    0054 = O 101E5890 SiegeAdminClient
 	0065 = R 101120B0 AMMGameClientClient
	0066 = R 100B5360 AMMDedicatedServerClient
	0067 = R 1014DD50 PlayerProfileServiceClient
	0068 = R 102BF650 ArmorServiceClient
 	0069 = R 10188A90 InventoryServiceClient
	006A = R 102886E0 LootServiceClient
	006B = R 10299610 WeaponServiceClient
	006C = R 1019D950 FriendsServiceClient
	006D =
	006E = R 1008B820 ChatServiceClient
	006F = R 102D61D0 MissionServiceClient
	0070 = R 10099EF0 PartyServiceClient
	0071 =
	0072 = R 1035C3B0 StatisticsServiceClient
	0073 = R 101B9320 AchievementsServiceClient
	0074 = R 10133B90 ProgressionServiceClient
	0075 = R 1011F140 DBGTelemetryClient
	0076 = R 102AC560 RewardServiceClient
	0077 = R 101EF520 StoreServiceClient
	0078 =
	0079 = R 1021E750 AdvertisementsServiceClient
	007A = R 10242D00 SkillsServiceClient
	007B = R 1024AE60 LoadoutServiceClient
	007D = R 10277F60 UnlockServiceClient
	007E = R 102A4900 AvatarServiceClient
	007F = R 102F5160 WeaponProficiencyServiceClient
	0080 = R 10304FD0 OpsProtocolServiceClient
	0082 = R 103261B0 ServerInfoClient
	0083 = R 102EAB40 LeaderboardServiceClient
	0084 =
	0085 = R 1032E0D0 PveArchetypeServiceClient
	0086 = R 10336BF0 InboxMessageServiceClient
	0087 = R 1033CC30 ProfanityFilterServiceClient
	0089 = R 1036D3D0 AbilityServiceClient
	008A =
	008B = R 1037D650 SurveyServiceClient
	138A = R 1040E290 OverlordNewsProtocolClient
	R=RDVDLL.dll O=ODSK.dll`

## RMC Request Processors


	0003 = O 10208FA0 NATTraversalRelayProtocolClient
	000E = O 10154EA0 GlobalNotificationEvent
	001B = O 1020DF40 MessageDeliveryProtocolClient
	R=RDVDLL.dll O=ODSK.dll`

## DO Processor

`O -> Quazal::ObjDupProtocol::ParseSpecificMessage`