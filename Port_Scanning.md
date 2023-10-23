# Definition
Port scanning is the process of inspecting TCP or UDP ports on a remote machine with the intention of detecting what services are running on the target and what potential attack vectors may exist.

# TCP Scanning
## Connect scanning

* The simplest TCP port scanning technique, usually called CONNECT scanning, relies on the three-way TCP handshake mechanism.

* Connect port scanning involves attempting to complete a three-way handshake with the target host on the specified port(s).

* If the handshake is completed, this indicates that the port is open.


```Bash
# TCP Netcat port scan on ports 3388-3390
> nc -nvv -w 1 -z 10.11.1.220 3388-3390
# -n :: numeric only ip adressess no DNS
# -v :: verbose use twice to be more verboose
# -w :: (secs) timeout for connects and final net reads
# -z :: zero I/O mode (will send no data, is used for scanning)
```

```Bash
(UNKNOWN) [10.11.1.220] 3390 (?) : Connection refused
(UNKNOWN) [10.11.1.220] 3389 (?) open
(UNKNOWN) [10.11.1.220] 3388 (?) : Connection refused
sent 0, rcvd 0
```

_Netcat is not a port scanner, but it can be used as such in a rudimentary way._
_Since it’s already present on many systems, we can repurpose some of its functionality to mimic a_
_basic port scan when we are not in need of a fully-featured port scanner._

# UDP Scanning

* UDP is stateless and does not involve a three-way handshake.

* An empty UDP packet is sent to a specific port. If the destination UDP port is open, the packet will be passed to the application layer and the response received will depend on how the application is programmed to respond to empty packets. 

* If the destination UDP port is closed, the target should respond with an ICMP port unreachable, that is sent by the UDP/IP stack of the target machine.

* Most UDP scanners tend to use the standard “ICMP port unreachable” message to infer the status of a target port. However, this method can be completely unreliable when the target port is filtered by a firewall. In fact, in these cases the scanner will report the target port as open because of the absence of the ICMP message.

```Bash
# UDP Netcat port scan on ports 3388-3390
> nc -nv -u -z -w 1 -z 10.11.1.115 160-162
# -n :: numeric only ip adressess no DNS
# -v :: verbose (use twice to be more verboose)
# -u :: perform a UDP scan
# -z :: zero I/O mode (will send no data, is used for scanning)
# -w :: (secs) timeout for connects and final net reads
```

```Bash
(UNKNOWN) [10.11.1.115] 161 (snmp) open
```

