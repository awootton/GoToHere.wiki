Every knot free command consists of an array of 'binary strings'. In Typescript this is a ```Buffer``` and in Go it's ```[]byte``` or ```byte[]``` in Java.

The first string is alway char and the possibilities are:

* 'P' Publish, or send, a message. The args are: address return-address message 
* 'S' Subscribe to an address. The args are: address 
* 'U' Unsubscribe to an address. The args are: address 
* 'L' Lookup an address and return the meta-information. The args are:address
* 'C' Connect. Doesn't have args but is always followed by 'token' an-access-token. Must be the first command.
* 'D' Disconnect,

Every one of these commands can be followed by additional 'strings' which are interpreted as key/value pairs and attached to the packet.

Since every string can be converted into a byte array it's trivial to parse a command line.

Example. In a terminal type:   

eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0.eyJleHAiOjE2Mjc0MjgzNDcsImlzcyI6Il85c2giLCJqdGkiOiI0RlliT2ZqSnE5RjR3cXUxa2s2RmVqd20iLCJpbiI6MzIsIm91dCI6MzIsInN1IjoyMCwiY28iOjIsInVybCI6Imtub3RmcmVlLm5ldCJ9.2CRyaP6fs-BaamxHdIgsWJxrnhpzLYEeQdF29_wGcsdj1fgeNRJ-n9LOdHVw7by7jTIi0LQupEPmXPBxTNGrCA

```nc localhost 7465```
then
```C token "eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0.eyJleHAiOjE2Mjc0MjgzNDcsImlzcyI6Il85c2giLCJqdGkiOiI0RlliT2ZqSnE5RjR3cXUxa2s2RmVqd20iLCJpbiI6MzIsIm91dCI6MzIsInN1IjoyMCwiY28iOjIsInVybCI6Imtub3RmcmVlLm5ldCJ9.2CRyaP6fs-BaamxHdIgsWJxrnhpzLYEeQdF29_wGcsdj1fgeNRJ-n9LOdHVw7by7jTIi0LQupEPmXPBxTNGrCA
"```





See FillPacket in [packets.go](https://github.com/awootton/knotfreeiot/blob/master/packets/packets.go) where there is an enumeration of packet types.

See [text-protocol](https://github.com/awootton/knotfreeiot/blob/master/iot/text-protocol.go) in the code which parses a command line into a struct ```packets.Universal{}``` which is then converted into a ```packets.Interface``` in ```func Text2Packet(text string) (packets.Interface, error)```