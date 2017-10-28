# Packet
In GoWorld, clients and server communicate using TCP/KCP/WebSocket data stream. Data are sent by packets. The packet structure is as follows:
```
[PayloadLength uint32][Payload ...byte]
```