# DO Join Response Message

* `BYTE Method				//1 for JoinResponseMessage`
* `BYTE Success			//bool for join success, should be 1`
* `DWORD clientStationID`
* `DWORD masterStationID`
* `WORD count				//0 for now, List of BootstrapStationURLs`