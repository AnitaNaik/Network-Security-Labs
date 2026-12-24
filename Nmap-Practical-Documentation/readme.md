About This Project
This repository contains my hands-on practical documentation of Nmap (Network Mapper), an open-source network scanning and enumeration tool.

I performed different Nmap scans using Kali Linux to understand network discovery, port scanning, service detection, and operating system detection.

The practical exercises were conducted on my own Windows system in a lab environment.

Tools & Technologies
Kali Linux
Nmap 7.95
Oracle VirtualBox
Practical Exercises
No.	Scan Technique	Command	Purpose
1	Basic TCP Scan	nmap <target>	Identify active hosts and TCP port states
2	TCP SYN Scan	nmap -sS <target>	Examine TCP port states using SYN packets
3	TCP Connect Scan	nmap -sT <target>	Scan ports by establishing TCP connections
4	UDP Scan	nmap -sU <target>	Examine UDP port states
5	Aggressive Scan	nmap -A <target>	Perform OS, service, script and traceroute detection
6	OS Detection	nmap -O <target>	Attempt to identify the target operating system
7	Service Version Detection	nmap -sV <target>	Identify service versions
8	Port Range Scan	nmap -p 1-1000 <target>	Scan a specified TCP port range
9	Timing Template	nmap -T4 <target>	Perform scanning with a faster timing template
10	No Ping	nmap -Pn <target>	Skip normal host discovery
11	Host Discovery	nmap -sn <target>	Discover active hosts without port scanning
12	Verbose Mode	nmap -v <target>	Display additional scanning details
What I Learned
Basic network scanning and host discovery.
Different TCP and UDP scanning techniques.
Identifying open, closed, and filtered port states.
Understanding OS and service version detection.
Specifying port ranges and adjusting scan timing.
Interpreting Nmap terminal outputs.
Understanding the importance of authorized network scanning.
Practical Documentation
The PDF contains:

Nmap command explanations.
Practical terminal screenshots.
Observations from scan results.
Learning outcomes for each exercise.
Overall conclusion.
Documentation: Nmap-Practical-Documentation.pdf

Disclaimer
All practical exercises were performed on my own system for educational purposes. Network scanning should only be performed on systems you own or have explicit permission to test.

Author
BCA Student | Cybersecurity Enthusiast
