# Packet
```
+----------------------+-----------------+
| PayloadLength uint32 | Payload ...byte |
+----------------------+-----------------+
```
In GoWorld, clients and server communicate using TCP/KCP/WebSocket data stream. Data are sent by packets. The size of the payload is `PayloadLength` bytes.

# Messages
The payload of packets is interpreted as messages. Each message consists of an uint16 message type and other data fields. We use real go code to show the format of each message. 
## Create Entity (Server -> Client)
```go
	packet.AppendUint16(MT_CREATE_ENTITY_ON_CLIENT)
	packet.AppendUint16(gid)
	packet.AppendClientID(clientid)
	packet.AppendBool(isPlayer)
	packet.AppendEntityID(entityid)
	packet.AppendVarStr(typeName)
	packet.AppendFloat32(x)
	packet.AppendFloat32(y)
	packet.AppendFloat32(z)
	packet.AppendFloat32(yaw)
	packet.AppendData(clientData)
```
## Destroy Entity (Server -> Client)
```go
	packet.AppendUint16(MT_DESTROY_ENTITY_ON_CLIENT)
	packet.AppendUint16(gid)
	packet.AppendClientID(clientid)
	packet.AppendVarStr(typeName)
	packet.AppendEntityID(entityid)
```




