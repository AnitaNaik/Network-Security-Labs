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

![DNS](screenshots/dns.png)

### DNS (testfire.net)

![DNS (testfire.net)](screenshots/dns-2.png)

### DNS queries

![DNS queries](screenshots/dns-queries.png)

### DNS queries (testfire.net)

![DNS queries (testfire.net)](screenshots/dns-queries-2.png)

### DNS responses

![DNS responses](screenshots/dns-responses.png)

### DNS and mDNS responses

![DNS and mDNS responses](screenshots/dns-responses-2.png)

### DNS query name

![DNS query name](screenshots/dns-query-name.png)

### UDP port 53

![UDP port 53](screenshots/udp-port-53.png)

### HTTP

![HTTP](screenshots/http.png)

### HTTP requests

![HTTP requests](screenshots/http-request.png)

### HTTP GET

![HTTP GET](screenshots/http-get.png)

### HTTP responses

![HTTP responses](screenshots/http-response.png)

### HTTP 200 OK

![HTTP 200 OK](screenshots/http-200.png)

### TCP

![TCP](screenshots/tcp.png)

### TCP port 80

![TCP port 80](screenshots/tcp-port-80.png)

### TCP port 443

![TCP port 443](screenshots/tcp-port-443.png)

### TCP SYN

![TCP SYN](screenshots/tcp-syn.png)

### Initial SYN

![Initial SYN](screenshots/tcp-syn-only.png)

### TCP FIN

![TCP FIN](screenshots/tcp-fin.png)

### TCP reset

![TCP reset](screenshots/tcp-reset.png)

### ARP

![ARP](screenshots/arp.png)

### ICMP

![ICMP](screenshots/icmp.png)

### Capture host TCP

![Capture host TCP](screenshots/ip-addr-tcp.png)

### Capture host UDP

![Capture host UDP](screenshots/ip-addr-udp.png)

### IP address

![IP address](screenshots/ip-addr.png)

### Source IP

![Source IP](screenshots/ip-src.png)

### Destination IP

![Destination IP](screenshots/ip-dst.png)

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
