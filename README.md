# Windows Firewall Configuration Demo

## Objective
Demonstrate basic firewall management skills by blocking and allowing specific ports.

## Steps Summary
1. Opened Windows Defender Firewall with Advanced Security.
2. Listed current inbound rules.
3. Added a rule to block inbound Telnet (Port 23).
4. Tested block with Telnet client (connection failed).
5. Added a rule to allow SSH (Port 22).
6. Removed the Telnet block rule to restore state.

## How Windows Firewall Filters Traffic
Windows Firewall inspects incoming and outgoing network traffic based on defined rules.  
- **Inbound rules** control what traffic is allowed into your computer.  
- **Outbound rules** control what traffic leaves your computer.  
Each rule is based on criteria like protocol, port number, IP address, and network profile.

## Screenshots
See the `screenshots/` folder for before, during, and after rule configurations.
