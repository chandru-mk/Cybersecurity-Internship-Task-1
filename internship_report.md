# Elevate Labs Cyber Security Internship
## Task 1 – Network Scanning Using Nmap

### 1. Objective
The objective of this task was to discover active hosts on a local network, identify open TCP ports, detect running services, and understand basic network security risks using Nmap.

### 2. Environment and Tools
- Operating System: Kali Linux
- Virtualization: Oracle VirtualBox
- Scanning Tool: Nmap 7.991
- Network Interface: eth0
- Kali IP Address: 10.85.27.205
- Network Range: 10.85.27.0/24

### 3. Methodology

**Step 1 – Network Discovery**

Command:
`sudo nmap -sn 10.85.27.0/24`

Result:
- Three active hosts were discovered.
- The Kali machine was identified as 10.85.27.205.
- Other discovered hosts were not subjected to port scanning.

**Step 2 – TCP SYN Scan**

Command:
`sudo nmap -sS --top-ports 100 10.85.27.205`

Result:
- TCP port 8000: Open
- 99 ports: Filtered

**Step 3 – Service Version Detection**

Command:
`sudo nmap -sS -sV -p 8000 10.85.27.205`

Result:
- Port: 8000/tcp
- Service: HTTP
- Detected version: SimpleHTTPServer 0.6
- Python version: 3.14.10

**Step 4 – Full TCP Port Scan**

A previously completed full scan examined all 65,535 TCP ports on 10.85.27.205.

Result:
- Port 8000: Open
- 65,534 ports: Filtered
- Duration: Approximately 17 minutes 34 seconds

**Step 5 – Localhost Full-Port Scan**

Command:
`sudo nmap -sS -p- --open 127.0.0.1`

Result:
- Port 8000: Open
- 65,534 ports: Closed
- Duration: 0.43 seconds

### 4. Findings

The main finding was an open HTTP service on TCP port 8000.

The service was running because a Python HTTP development server had been started for testing.

The scan results show that port states can differ depending on the target address and network filtering.

### 5. Security Risks

- An accessible HTTP server may expose files from its serving directory.
- Unnecessary open ports can increase the attack surface.
- Development servers are not designed for production deployment.
- Services should be restricted to trusted users and networks.

### 6. Recommendations

1. Stop services when they are no longer needed.
2. Restrict unnecessary network access using firewall rules.
3. Avoid exposing development servers to untrusted networks.
4. Keep the operating system and software updated.
5. Review open ports regularly.

### 7. Conclusion

This task provided practical experience in network discovery, TCP SYN scanning, full-port scanning, and service version detection using Nmap.

It helped develop an understanding of open, closed, and filtered ports and the importance of securing network services.

### 8. Project Evidence

- `scan_results/` – Nmap scan output files.
- `screenshots/` – Terminal screenshots.
- `analysis/security_analysis.md` – Security observations and recommendations.
- `README.md` – Project overview and documentation.

### 9. Scope and Authorization

Network discovery was performed on the local network. Port-level testing was limited to the user's own Kali Linux machine and localhost. No authorization to scan other network devices was assumed.
