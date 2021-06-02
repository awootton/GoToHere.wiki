Every knot free command consists of an array of 'binary strings'. In Typescript this is a ```Buffer``` and in Go it's ```[]byte```
The first string is alway char and the possibilities are:

* 'P' Publish, or send, a message. The args are: address return-address message 
* 'S' Subscribe to an address. The args are: address 
* 'U' Unsubscribe to an address. The args are: address 
* 'L' Lookup an address and return the meta-information. The args are:address
* 'C' Connect. Doesn't have args but is always followed by 'token' an-access-token. Must be the first command.
* 'D' Disconnect,

Example: 





See FillPacket in [packets.go](https://github.com/awootton/knotfreeiot/blob/master/packets/packets.go) where there is an enumeration of packet types.

See [text-protocol](https://github.com/awootton/knotfreeiot/blob/master/iot/text-protocol.go) in the code which parses a command line into a struct ```packets.Universal{}``` which is then converted into a ```packets.Interface``` in ```func Text2Packet(text string) (packets.Interface, error)```