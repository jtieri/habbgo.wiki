# About

Format for documenting a packet:

`[headerID] - Name`
```
Base64 Header:
Desc:
Payload:
```

# Tmp List of Packets
GET_FURNI_RECYCLER_CONFIGURATION - 222 - C^  (Recycler Handler)  
GET_FURNI_RECYCLER_STATUS        - 223 - C_  (Recycler Handler)  
SCR_GET_USER_INFO                - 26  - @Z  (Club Handler)  
MESSENGERINIT                    - 1   - @L  (Messenger Handler)  
GETUSERFLATCATS                  - 151 - BW  (Navigator Handler)  

# Incoming [client->server]

### [4] - TRY_LOGIN 
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [5] - VERSIONCHECK
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [6] - UNIQUEID
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [7] - GET_INFO
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [8] - GET_CREDITS
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [47] - GET_PASSWORD
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [58] - LANGCHECK
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [105] - BTCKS
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [157] - GETAVAILABLEBADGES
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [181] - GET_SESSION_PARAMETERS
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [196] - PONG
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [202] - GENERATEKEY 
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [204] - SSO
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [206] - INIT_CRYPTO
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [207] - SECRETKEY
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [212] - GET_AVAILABILITY_TIME
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```

### [228] - GET_SOUND_SETTING
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

### [229] - SET_SOUND_SETTING - 229
```
Base64 Header: 
Desc: Found in Login Handler Class. 
Payload: 
```

`[1170] - VERSIONCHECK`
```
Base64 Header: RR
Desc: Found in Login Handler Class.
Payload:[#integer:getIntVariable("client.version.id"), #string:tClientURL, #string:tExtVarsURL]
        e.g. (from v26) YdA@@@Vexternal_variables.txt
```

# Outgoing [server->client]

### [-1] - Disconnect
```
Base64 Header: ??
Desc: Found in Login Handler Class. This packet is sent from the client to signal a disconnected session/connection.
Payload: Empty
```

### [0] - Hello
```
Base64 Header: @@
Desc: Found in Login Handler Class. This packet is sent from the server to initialize handshake; it begins the encryption initialization
      stage of handshake.
Payload: Empty
```

### [1] - SecretKey
```
Base64 Header: @A
Desc: Found in Login Handler Class.
Payload:
```

### [2] - Rights
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [3] - LoginOK
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```


### [5] - UsrObj
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [33] - Err
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [35] - UserBanned
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [50] - Ping
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [52] - EPSNotify
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [139] - SystemBroadcast
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [141] - CheckSum
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [161] - ModAlert
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [229] - AvailableBadges
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [257] - SessionParameters
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [277] - CryptoParameters
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [278] - EndCrypto
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [287] - HotelLogout
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [308] - SoundSetting
```
Base64 Header: 
Desc: Found in Login Handler Class.
Payload:
```

### [290] - AvailabilityStatus
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```

### [291] - InfoHotelClosing
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```

### [292] - InfoHotelClosed
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```

### [293] - AvailabilityTime
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```

### [294] - LoginFailedHotelClosed
```
Base64 Header: 
Desc: Found in Opening Hours Handler Class. 
Payload: 
```