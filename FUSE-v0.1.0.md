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
