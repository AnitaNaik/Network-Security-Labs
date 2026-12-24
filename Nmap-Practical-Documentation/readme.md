
# Nmap Practical Documentation

## 📌 About This Project

This repository contains my hands-on practical documentation of **Nmap (Network Mapper)**, an open-source network scanning and enumeration tool.

I performed different Nmap scans using Kali Linux to understand network discovery, port scanning, service detection, and operating system detection.

The practical exercises were conducted on my own Windows system in a lab environment.

## 🛠️ Tools & Technologies

- **Operating System:** Kali Linux
- **Scanning Tool:** Nmap 7.95
- **Virtualization:** Oracle VirtualBox

## 🔍 Practical Exercises

The following Nmap scanning techniques and options were explored:

| No. | Scan Technique | Command | Purpose |
|:---:|---|---|---|
| 1 | Basic TCP Scan | `nmap` | Identify active hosts and TCP port states |
| 2 | TCP SYN Scan | `nmap -sS` | Examine TCP port states using SYN packets |
| 3 | TCP Connect Scan | `nmap -sT` | Scan ports by establishing TCP connections |
| 4 | UDP Scan | `nmap -sU` | Examine UDP port states |
| 5 | Aggressive Scan | `nmap -A` | Perform OS, service, script and traceroute detection |
| 6 | OS Detection | `nmap -O` | Attempt to identify the target operating system |
| 7 | Service Version Detection | `nmap -sV` | Identify service versions |
| 8 | Port Range Scan | `nmap -p 1-1000` | Scan a specified TCP port range |
| 9 | Timing Template | `nmap -T4` | Perform scanning with a faster timing template |
| 10 | No Ping | `nmap -Pn` | Skip normal host discovery |
| 11 | Host Discovery | `nmap -sn` | Discover active hosts without port scanning |
| 12 | Verbose Mode | `nmap -v` | Display additional scanning details |

## 📚 What I Learned

Through these practical exercises, I gained an understanding of:

- Basic network scanning and host discovery.
- Different TCP and UDP scanning techniques.
- Identifying open, closed, and filtered port states.
- Understanding OS and service version detection.
- Specifying port ranges and adjusting scan timing.
- Interpreting Nmap terminal outputs.
- Understanding the importance of authorized network scanning.

## 📄 Practical Documentation

The PDF documentation includes:

- Nmap command explanations.
- Practical terminal screenshots.
- Observations from scan results.
- Learning outcomes for each exercise.
- Overall conclusion.

**View the practical documentation:**

[Nmap-Practical-Documentation.pdf](./Nmap-Practical-Documentation.pdf)

## ⚠️ Disclaimer

All practical exercises were performed on my own system for educational purposes.

Network scanning should only be performed on systems you own or have explicit permission to test.

## 👩‍💻 Author

**BCA Student | Cybersecurity Enthusiast**
