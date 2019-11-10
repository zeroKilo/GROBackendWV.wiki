# Login with Custom Data
this packet is send after login button is pressed, it contains the username and password, the online key is an empty string

## Request Packet Structure
`

	public string user;
	public string className;
	public string username;
	public string onlineKey;
	public string password;`

after user and classname follow two uints, the latter one contains the remaining bytes, and the one before the same size + 4.

Example: 
`

	03 00 77 76 00 21 00 55 62 69 41 75 74 68 65 6E 74 69 63 61 74 69 6F 6E 4C 6F 67 69 6E 43 75 73 74 6F 6D 44 61 74 61 00 13 00 00 00 0F 00 00 00 03 00 77 76 00 01 00 00 05 00 74 65 73 74 00
	= {
		03 00 77 76 00 //username
		21 00 55 62 69 41 75 74 68 65 6E 74 69 63 61 74 69 6F 6E 4C 6F 67 69 6E 43 75 73 74 6F 6D 44 61 74 61 00 //classname
		13 00 00 00 //remaining size
		0F 00 00 00 //remaining size 
		03 00 77 76 //login name
		00 01 00 00 //online key
		05 00 74 65 73 74 00 //password
	}
	[RMC Packet : Proto = Authentication CallID=8 MethodID=2]
		[LoginCustomData Request : user=wv className=UbiAuthenticationLoginCustomData]
			[Username   : wv]
			[Online Key : ]
			[Password   : test]`

## Response Packet Structure 
