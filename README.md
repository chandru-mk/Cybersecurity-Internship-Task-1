# Cyber Security Internship – Task 1
## Network Scanning Using Nmap

### 1. Project Overview
This project was completed as part of the Elevate Labs Cyber Security Internship.

The objective was to learn how to identify active hosts, scan TCP ports, detect open services, and understand basic network security risks using Nmap.

### 2. Tools Used
- Kali Linux
- Nmap 7.991
- Python HTTP Server
- VirtualBox

### 3. Network Configuration
- Network: `10.85.27.0/24`
- Kali Linux IP: `10.85.27.205`
- Network interface: `eth0`

### 4. Scanning Activities

#### A. Network Discovery
Command:
`sudo nmap -sn 10.85.27.0/24`

The scan identified three active hosts on the local network. Only the user's own Kali machine was selected for port scanning.

#### B. TCP SYN Scan
Command:
`sudo nmap -sS --top-ports 100 10.85.27.205`

Result:
- Port 8000/tcp – Open
- 99 ports – Filtered

#### C. Service and Version Detection
Command:
`sudo nmap -sS -sV -p 8000 10.85.27.205`

Result:
- Port: 8000/tcp
- Service: HTTP
- Version: SimpleHTTPServer 0.6
- Python version: 3.14.10

#### D. Full-Port Scan of Kali Host
A previously completed full TCP scan of `10.85.27.205` examined all 65,535 TCP ports.

Result:
- 8000/tcp – Open
- 65,534 ports – Filtered
- Scan duration: approximately 17 minutes 34 seconds

#### E. Full-Port Scan of Localhost
Command:
`sudo nmap -sS -p- --open 127.0.0.1`

Result:
- 8000/tcp – Open
- 65,534 ports – Closed
- Scan duration: 0.43 seconds

### 5. Security Analysis
Port 8000 was open because a Python HTTP server was running on the Kali machine.

Potential risks:
- An HTTP development server may expose files from its serving directory.
- If accessible from other devices, unauthorized users may access the server.
- Development servers are not intended for production use.

Recommendations:
- Stop the server when it is not required.
- Avoid exposing development servers to untrusted networks.
- Use firewall rules to restrict unnecessary access.
- Regularly check open ports and running services.

### 6. Conclusion
This task provided practical experience with Nmap network discovery, TCP SYN scanning, full-port scanning, and service version detection.

It also demonstrated the importance of identifying open ports and understanding their potential security risks.

### 7. Evidence
Screenshots and Nmap scan output files are available in the `screenshots/` and `scan_results/` folders.

### Disclaimer
Scanning was limited to the user's own Kali Linux machine for port-level testing. Network discovery results do not imply permission to scan other devices.
