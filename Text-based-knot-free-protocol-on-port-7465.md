Every knot free command consists of an array of 'binary strings'. In Typescript this is a ```Buffer``` and in Go it's ```[]byte```
The first string is alway char and the possibilities are:

* 



See: [text-protocol](https://github.com/awootton/knotfreeiot/blob/master/iot/text-protocol.go) in the code which parses a command line into a struct ```packets.Universal{}``` which is then converted into a ```packets.Interface``` in ```func Text2Packet(text string) (packets.Interface, error)```