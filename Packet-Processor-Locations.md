# Location of Packet Processor for different Protocols

## RMC Response Processors

`

        0003 = O 10208FA0 NATTraversalRelay
	000A = O 10147F40 AuthenticationServiceClient
	000B =            SecureConnectionClient
	0010 =            MatchMaking???
    0011 =            SiegeClient
	0013 =            HealthClient
 	0014 = O 10228EF0 FriendsClient
	0015 = O 102233C0 MatchMakingBasicProtocol
	0018 = O 101FBEB0 PersistentStoreClient
	001B = O 1020AF80 MessageDeliveryClient
         = O 1020DF40 MessageDeliveryServer
	001D = O 10196ED0 UbiAccountManagementClient
        001E = O 103ACF30 GeoLocalizationClient
    001F =            NewsClient
	0023 = O 101F9320 PrivilegesClient
 	0024 = O 101B4AC0 TelemetryServiceClient/TrackingClient
	0027 =            LocalizationClient
	002A =            GameSessionClient
	002C =            SubAccountManagementClient
	002D =            IP2LocationClient
	002E =            IP2LocationAdminClient
	0030 =            SkillRatingClient
	0031 =            UplayWinClient
	0032 = O 10222770 MatchMakingExtendedProtocol
	0033 =            TitleStorageClient
	0037 =            PlayerStatsClient
    0054 =            SiegeAdminClient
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

`

	0003 = O 10208FA0 NATTraversalRelayProtocolClient
	000E = O 10154EA0 GlobalNotificationEvent
	001B = O 1020DF40 MessageDeliveryProtocolClient
	R=RDVDLL.dll O=ODSK.dll`

## DO Processor

`-> Quazal::ObjDupProtocol::ParseSpecificMessage`