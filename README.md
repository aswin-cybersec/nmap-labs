# Nmap Network Scanning Practice Labs

## Objective
Practice network reconnaissance and host discovery using 
Nmap — a core tool used in IT Support and SOC roles.

## Tools Used
- Nmap
- Windows / Linux terminal
- VirtualBox (local lab environment)

## Labs Covered

| # | Lab | Command Used |
|---|---|---|
| 01 | Basic host discovery | `nmap -sn 192.168.1.0/24` |
| 02 | Open port scanning | `nmap -sV 192.168.1.1` |
| 03 | OS detection | `nmap -O 192.168.1.1` |
| 04 | Aggressive scan | `nmap -A 192.168.1.1` |
| 05 | Scan specific ports | `nmap -p 22,80,443 192.168.1.1` |

## Key Learnings
- How to discover live hosts on a network
- How to identify open ports and running services
- How to detect OS information remotely
- Understanding network exposure from attacker's view

## Real-World Use
In IT Support: verify which ports are open on a server.
In SOC: identify unauthorized services running on the network.

## Skills Demonstrated
`Nmap` `Network Scanning` `Port Analysis` `Reconnaissance` 
`Networking` `SOC Fundamentals`
