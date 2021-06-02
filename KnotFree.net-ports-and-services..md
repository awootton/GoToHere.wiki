There's mqtt 3.5 and 5 on the usual ports. Note that the mqtt support is partial. There will be no support for QOS (that is handled another way) or for wildcard subscriptions (doesn't scale).

port 80 (port 8085 in local development) serves the static content and will also upgrade to a websocket mqtt connection. This is how we connect from within a browser. (needs example)

port 1883 is mqtt. (needs example)

port 7465 is a [text based version](https://github.com/awootton/GoToHere/wiki/Text-based-knot-free-protocol-on-port-7465) of the knotfree protocol. You can literally netcat into the service and issue commands.  

Port 8384 serves the binary knotfree protocol. 

port 9102 serves metrics at http://knotfree.net:9102/metrics


