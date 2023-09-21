### ifconfig
`ifconfig` stands for "interface configuration." It is a command-line tool in Linux used to configure and display network interfaces.

**Basic Usage**
```
ifconfig 
```
When executed without arguments, `ifconfig` shows details of all active network interfaces.

**Key Output Information**
* Interface Name (e.g., eth0): Name of the network interface.
* Link Encapsulation: Type of data link layer (Ethernet, loopback, etc.).
* MAC Address: Unique hardware address of the interface.
* IP Address: Assigned IP address for the interface.
* Subnet Mask: Defines the network portion of the IP address.
* Broadcast Address: Address used for broadcasting to all devices in the network.
* MTU (Maximum Transmission Unit): Maximum packet size that can be transmitted over the network.

### route
"route" command in Linux helps manage network routing tables. Routing tables determine how data packets travel between networks.

**Basic Usage**
```
route
```
Running `route` without options shows the routing table.

**Key Output Information**
* Destination: Destination network or host.
* Gateway: IP address of the next hop for forwarding packets.
* Genmask: Subnet mask for the destination network.
* Flags: Additional information about the route.
* Metric: Priority or cost of the route.

**Adding and Deleting Routes**
```
route add [destination] gw [gateway] adds a new route.
route del [destination] deletes a route.
```

### ping
`ping` is a basic networking command used to test connectivity between devices. It checks if a target host is reachable across a network.

**Basic Usage**
```
ping Destination IP/host
```

**Key Output Information**
* Destination IP: IP address of the host being pinged.
* Packet Size: Size of data packets being sent.
* Time to Live (TTL): Number of hops a packet can take before being discarded.
* Round-Trip Time: Time taken for data to travel to the destination and back.
* Packet Loss: Percentage of packets lost during transmission.

### netstat
`netstat` is a command-line tool to display network-related information. It provides insights into active network connections, routing tables, and more.

**Basic Usage**
```
netstat -i       ## to view interfaces
netstat -antp    ## to view all established connections in different ports in network
```

**Key Output Information**
* Proto: Protocol used for the connection (TCP, UDP).
* Local Address: Source IP address and port.
* Foreign Address: Destination IP address and port.
* State: Current state of the connection (ESTABLISHED, LISTENING, etc.).
* PID: Process ID of the application managing the connection.

### traceroute
`traceroute` is a tool to trace the path that data packets take across a network. It shows each step a packet makes, revealing the route's "hops."

**Basic Usage**
```
traceroute Destination IP/host
```
* Displays the route as a list of hops.
* Shows each hop's IP address, round-trip time, and host name.

**Key Output Information**
* Hop Number: Sequential number indicating the hop's position.
* IP Address: IP address of the router at that hop.
* Round-Trip Time: Time taken for data to travel to the hop and back.
* Host Name: Domain name of the router, if available.

### whois, nslookup
`whois` command can be used to lookup/search for any information in a WHOIS database which widely stores the registered users of an Internet resource, such as a domain name or an IP address block.
```
whois google.com
```

`nslookup` finds information about a named domain. By default, nslookup translates a domain name to an IP address
```
nslookup google.com
```







