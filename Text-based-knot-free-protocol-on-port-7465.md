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

```nc localhost 7465```

Which is netcat to the server. Then:

```
C token "eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0.eyJleHAiOjE2NTEyODUzMzMsImlzcyI6Il85c2giLCJqdGkiOiJTVnJTNUlBYy03eklyNDgxMU1JeEYydDkiLCJpbiI6MTAwMDAwMCwib3V0IjoxMDAwMDAwLCJzdSI6MjAwMDAwLCJjbyI6MjAwMDAwLCJ1cmwiOiJrbm90ZnJlZS5uZXQifQ.wXgyiPWM7xNnpL_Ihvs3reCsRKWZC0zqIVPrbMPe30h20vHpiBn8jbtw_mcAaHe3mJdCbXgXkY7u_nIgO7C7Cg"
```

Which is Connect and then an access token. (the one above might even work) Then:

```S a-channel```

Which is a Subscribe. Now this terminal window is getting delivery service to the address 'a-channel'.

Now, in a different terminal window: 

```
nc localhost 7465
C token "eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0.eyJleHAiOjE2NTEyODUzMzMsImlzcyI6Il85c2giLCJqdGkiOiJTVnJTNUlBYy03eklyNDgxMU1JeEYydDkiLCJpbiI6MTAwMDAwMCwib3V0IjoxMDAwMDAwLCJzdSI6MjAwMDAwLCJjbyI6MjAwMDAwLCJ1cmwiOiJrbm90ZnJlZS5uZXQifQ.wXgyiPWM7xNnpL_Ihvs3reCsRKWZC0zqIVPrbMPe30h20vHpiBn8jbtw_mcAaHe3mJdCbXgXkY7u_nIgO7C7Cg"
P a-channel anon "hello world"
```
and the first window will receive the message. It really is that simple. The binary versions and the mqtt are more general but work the same. 

See FillPacket in [packets.go](https://github.com/awootton/knotfreeiot/blob/master/packets/packets.go) where there is an enumeration of packet types.

See [text-protocol](https://github.com/awootton/knotfreeiot/blob/master/iot/text-protocol.go) in the code which parses a command line into a struct ```packets.Universal{}``` which is then converted into a ```packets.Interface``` in ```func Text2Packet(text string) (packets.Interface, error)```