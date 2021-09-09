# About

Format for documenting a packet:

`[headerID] - Name`
```
Base64 Header:
Desc:
Payload:
```

# Incoming [client->server]

# Outgoing [server->client]

### [0] - Hello
```
Base64 Header: @@
Desc:
Payload:
```

### [1] - SecretKey
```
Base64 Header: @A
Desc:
Payload:
```

# List of all packets (working through this)
server->client
----------------------------
  -1, Disconnect
  0, Hello
  1, SecretKey
  2, Rights
  3, LoginOK
  5, UserObj
  33, Err
  35, UserBanned
  50, Ping
  52, EPSnotify
  139, SystemBroadcast
  141, CheckSum
  161, ModAlert
  229, AvailableBadges
  257, SessionParameters
  277, CryptoParameters
  278, EndCrypto
  287, HotelLogout
  308, SoundSetting
  
  client->server
  ------------------------
  TRY_LOGIN - 4
  VERSIONCHECK - 5
  UNIQUEID - 6
  GET_INFO - 7
  GET_CREDITS - 8
  GET_PASSWORD - 47
  LANGCHECK - 58
  BTCKS - 105
  GETAVAILABLEBADGES - 157
  GET_SESSION_PARAMETERS - 181
  PONG - 196
  GENERATEKEY - 202
  SSO - 204
  INIT_CRYPTO - 206
  SECRETKEY - 207
  GET_SOUND_SETTING - 228
  SET_SOUND_SETTING - 229