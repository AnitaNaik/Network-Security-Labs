# Wireshark Practical Exercises

Capturing and analysing live network traffic with Wireshark, using display filters to study DNS, HTTP, TCP, UDP, ARP and ICMP.

## Objectives

- Capture packets on a network interface (`eth0`).
- Isolate traffic by protocol, port, IP address and TCP flag.
- Observe name resolution, connection setup and teardown, and web requests.

## Lab setup

| Item | Detail |
|---|---|
| Tool | Wireshark |
| Interface | `eth0` |
| Capture machine | `10.53.225.159` |
| DNS server | `10.53.225.56` |
| Other LAN host | `10.53.225.158` (`DESKTOP-NHFE191`) |

## Display filters used

### DNS

| Filter | Shows |
|---|---|
| `dns` | All DNS traffic |
| `dns.flags.response==0` | DNS queries |
| `dns.flags.response==1` | DNS responses |
| `dns.qry.name` | Packets that contain a query name |
| `udp.port==53` | Traffic on the DNS port over UDP |

### HTTP

| Filter | Shows |
|---|---|
| `http` | All HTTP traffic |
| `http.request` | HTTP requests |
| `http.request.method=="GET"` | GET requests only |
| `http.response` | HTTP responses |
| `http.response.code==200` | Successful (200 OK) responses |

### TCP

| Filter | Shows |
|---|---|
| `tcp` | All TCP traffic |
| `tcp.port==80` | HTTP port traffic |
| `tcp.port==443` | HTTPS port traffic |
| `tcp.flags.syn==1` | SYN and SYN-ACK packets |
| `tcp.flags.syn==1 && tcp.flags.ack==0` | Connection attempts (initial SYN) |
| `tcp.flags.fin==1` | Connection closing |
| `tcp.flags.reset==1` | Connection resets |

### IP addresses

| Filter | Shows |
|---|---|
| `ip.addr==10.53.225.158` | Traffic to or from the host |
| `ip.src==10.53.225.158` | Traffic sent by the host |
| `ip.dst==10.53.225.159` | Traffic received by the capture machine |
| `ip.addr==10.53.225.159 && tcp` | The capture machine's IPv4 TCP traffic |
| `ip.addr==10.53.225.159 && udp` | The capture machine's IPv4 UDP traffic |

### Other protocols

| Filter | Shows |
|---|---|
| `arp` | IP-to-MAC address resolution |
| `icmp` | Ping requests, replies and error messages |

## Screenshots

### DNS

Objective: View all DNS traffic.

Filter: dns

![DNS](screenshots/dns.png)

Observation: DNS queries and their responses for google.com appear in pairs.

### DNS queries

Objective: Show only DNS queries.

Filter: dns.flags.response==0

![DNS queries](screenshots/dns-queries.png)

Observation: The capture host sends A, AAAA and HTTPS queries to 10.53.225.56.


### DNS responses

Objective: Show only DNS responses.

Filter: dns.flags.response==1

![DNS responses](screenshots/dns-responses.png)

Observation: 10.53.225.56 returns answers to the capture host.

### DNS and mDNS responses

Objective: Show only DNS responses.

Filter: dns.flags.response==1

![DNS and mDNS responses](screenshots/dns-responses-2.png)

Observation: The filter also matches mDNS responses from local devices.

### DNS query name

Objective: Show packets that contain a query name.

Filter: dns.qry.name

![DNS query name](screenshots/dns-query-name.png)

Observation: Both DNS and mDNS packets appear.

### UDP port 53

Objective: Show DNS traffic by port.

Filter: udp.port==53

![UDP port 53](screenshots/udp-port-53.png)

Observation: Queries go to port 53 over UDP and responses come back from it.

### HTTP

Objective: View all HTTP traffic.

Filter: http

![HTTP](screenshots/http.png)


Observation: A GET request is followed by a 200 OK response.

### HTTP requests

Objective: Show only HTTP requests.

Filter: http.request

![HTTP requests](screenshots/http-request.png)

Observation: GET /success.txt was sent over IPv4 and IPv6.

### HTTP GET

Objective: Show only GET requests.

Filter: http.request.method=="GET"

![HTTP GET](screenshots/http-get.png)

Observation: A GET request for /success.txt?ipv6 is shown.

### HTTP responses

Objective: Show only HTTP responses.

Filter: http.response

![HTTP responses](screenshots/http-response.png)

Observation: Two text/plain responses were received.

### HTTP 200 OK

Objective: Show successful responses.

Filter: http.response.code==200

![HTTP 200 OK](screenshots/http-200.png)

Observation: Both responses have status 200 OK.

### TCP

Objective: View all TCP traffic.

Filter: tcp

![TCP](screenshots/tcp.png)

Observation: Handshake packets and TLS Client Hello messages are visible.

### TCP port 80

Objective: Show traffic on the HTTP port.

Filter: tcp.port==80

![TCP port 80](screenshots/tcp-port-80.png)

Observation: The handshake, GET, 200 OK and FIN packets are visible.

### TCP port 443

Objective: Show traffic on the HTTPS port.

Filter: tcp.port==443

![TCP port 443](screenshots/tcp-port-443.png)

Observation: SYN packets to 65.61.137.117 are repeatedly retransmitted.

### TCP SYN

Objective: Show packets with the SYN flag.

Filter: tcp.flags.syn==1

![TCP SYN](screenshots/tcp-syn.png)

Observation: Both SYN and SYN-ACK packets appear.

### Initial SYN


Objective: Show connection attempts only.

Filter: tcp.flags.syn==1 && tcp.flags.ack==0


![Initial SYN](screenshots/tcp-syn-only.png)

Observation: SYN packets to port 443 appear, plus an ICMP unreachable message.

### TCP FIN

Objective: Show connections being closed.

Filter: tcp.flags.fin==1

![TCP FIN](screenshots/tcp-fin.png)

Observation: FIN packets appear, several of them retransmitted.

### TCP reset

Objective: Show reset connections.

Filter: tcp.flags.reset==1

![TCP reset](screenshots/tcp-reset.png)

Observation: RST packets are sent to port 443.

### ARP

Objective: Observe IP-to-MAC resolution.

Filter: arp

![ARP](screenshots/arp.png)

Observation: "Who has" requests are answered with MAC addresses.

### ICMP

Objective: Observe ping traffic.

Filter: icmp

![ICMP](screenshots/icmp.png)

Observation: Echo requests to 142.251.222.142 got replies, except sequence numbers 4 and 5.

### Capture host TCP


Objective: Show TCP traffic of the capture host.

Filter: ip.addr==10.53.225.159 && tcp

![Capture host TCP](screenshots/ip-addr-tcp.png)


Observation: ACK, FIN, RST and TLS packets are visible.

### Capture host UDP

Objective: Show UDP traffic of the capture host.

Filter: ip.addr==10.53.225.159 && udp

![Capture host UDP](screenshots/ip-addr-udp.png)

Observation: DNS and DHCP packets are visible.

### IP address

Objective: Show traffic to or from one host.

Filter: ip.addr==10.53.225.158

![IP address](screenshots/ip-addr.png)

Observation: The host sends mDNS service discovery messages.

### Source IP

Objective: Show packets sent by one host.

Filter: ip.src==10.53.225.158

![Source IP](screenshots/ip-src.png)

Observation: SSDP and mDNS multicast packets are visible.

### Destination IP

Objective: Show packets received by the capture host.

Filter: ip.dst==10.53.225.158

![Destination IP](screenshots/ip-dst.png)

Observation: DNS responses and an ICMP unreachable message are visible.


## Observations

- **DNS:** `A` (IPv4) and `AAAA` (IPv6) records were requested for domains including `google.com`, `example.org`, `yenepoya.edu.in` and `testfire.net`.
- **HTTP:** `GET /success.txt` requests returned `200 OK`. The path is consistent with Firefox's connectivity check.
- **TCP:** The capture shows SYN, SYN-ACK and ACK packets, FIN packets closing connections, RST packets and some retransmissions.
- **Unanswered connections:** Repeated SYN retransmissions to `65.61.137.117:443` (the address returned for `testfire.net`) suggest the server was not replying on that port.
- **TLS:** Client Hello messages show the server name (SNI), even though the data that follows is encrypted.
- **ARP:** Hosts broadcast "Who has" requests and receive replies giving the MAC address.
- **ICMP:** Pings to `142.251.222.142` received replies, except sequence numbers 4 and 5. "Destination unreachable (Network unreachable)" messages also appeared.
- **Local discovery:** `10.53.225.158` sent MDNS and SSDP multicast traffic to discover services on the network.

## Conclusion

Display filters make it quick to pick out specific activity from a large capture. The exercises show how a name is resolved, how a TCP connection opens and closes, and how much is visible in unencrypted traffic.

## Disclaimer

This work was done for educational purposes. Capture traffic only on networks you own or have permission to monitor.
