# Security Analysis – Nmap Network Scanning

## 1. Introduction
This document explains the security observations from the Nmap scanning task completed during the Elevate Labs Cyber Security Internship.

The objective was to identify open ports, detect running services, and understand possible security risks.

## 2. Identified Open Port

| Port | Protocol | Service | Detection |
|---|---|---|---|
| 8000 | TCP | HTTP | Python SimpleHTTPServer 0.6 |

The service was detected on the Kali Linux machine at `10.85.27.205`.

## 3. Purpose of Port 8000
Port 8000 was open because a Python HTTP development server was running.

This server can provide HTTP access to files in its serving directory.

## 4. Potential Security Risks

### A. Unauthorized Access
If the server is reachable by other devices, unauthorized users may access the content it serves.

### B. Information Exposure
Files in the server's working directory may become accessible to users who can connect to it.

### C. Unnecessary Network Exposure
Leaving a development server running when it is not needed increases the available network attack surface.

### D. Lack of Production Security
Python's basic HTTP server is intended for development and testing, not production hosting.

## 5. Security Recommendations

1. Stop the HTTP server after testing by pressing `Ctrl + C` in its terminal.
2. Avoid running development servers on public or untrusted networks.
3. Use firewall rules to restrict access to unnecessary ports.
4. Keep software and operating systems updated.
5. Avoid storing sensitive files in the server's document directory.
6. Regularly inspect open ports and running services.

## 6. Conclusion
The scan identified TCP port 8000 as open on the Kali Linux machine. Service detection identified Python SimpleHTTPServer 0.6.

This exercise demonstrated how Nmap can help identify network services and how unnecessary service exposure can create security risks.

**Note:** These findings are from a controlled lab exercise. Network discovery does not authorize scanning other devices.
