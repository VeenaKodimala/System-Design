# CLIENT - SERVER ARCHITECTURE
***Server*** - It is where out DB, disk,applications are deployed.

When the user tries to send as request or communicate with server, this is what called as Client-Server architecture. Clients ae basically web browsers, or game UI etc.

### Advantages
- My server knows all the info regrading my application. If a user has to blocked, it can be done on the server level. The changes can be managed centrally.
- Scalability is easier. Like increasing CPU, DB size etc.
- Everone in the world will be able to accesss my application, since it is in internet.

### Disadvantages
- Single point of failure.
- Network congestion - slowness in response.
- Security risk - what if my server is compromised?? like it doesn't have any securities.

## NETWORK PROTOCOLS: 
Set of rules and conventions that define how data is sent and received over a netwrok. Defines how devices communicate over each other.
## 🌐 Network Protocols – Visual Memory Map

```
NETWORKING
│
├── 📦 Application Layer (User-facing protocols)
│   │
│   ├── 🌍 Web
│   │   ├── HTTP (80)
│   │   │   → Transfers web pages between client & server
│   │   │   → Stateless (each request independent)
│   │   │
│   │   └── HTTPS (443)
│   │       → HTTP + TLS encryption
│   │       → Secure communication (confidential + tamper-proof)
│   │
│   ├── 📁 File Transfer
│   │   ├── FTP (21)
│   │   │   → Basic file transfer protocol
│   │   │   → Insecure (plain text credentials)
│   │   │
│   │   ├── FTPS (21/990)
│   │   │   → FTP + TLS encryption
│   │   │   → Same structure, but secure
│   │   │
│   │   └── SFTP (22)
│   │       → File transfer over SSH (not FTP)
│   │       → Single secure connection, widely used
│   │
│   ├── 📧 Email
│   │   ├── SMTP (25/587/465)
│   │   │   → Sends emails (client → server, server → server)
│   │   │
│   │   ├── IMAP (143/993)
│   │   │   → Syncs emails across devices
│   │   │
│   │   └── POP3 (110/995)
│   │       → Downloads emails locally (less sync)
│   │
│   ├── 🌐 Network Services
│   │   ├── DNS (53)
│   │   │   → Converts domain → IP address
│   │   │
│   │   └── DHCP (67/68)
│   │       → DHCP automatically assigns IP addresses   network configuration to devices, enabling them to communicate without manual setup.
│
├── 🚚 Transport Layer (End-to-end delivery)
│   │
│   ├── TCP
│   │   → Reliable, ordered, connection-oriented
│   │   → Handles retransmission and flow control
│   │
│   └── UDP
│       → Fast, connectionless, no guarantee
│       → Used in streaming, gaming, DNS
│
├── 🧭 Network Layer (Routing)
│   │
│   ├── IP
│   │   → Provides addressing & routing across networks
│   │
│   ├── ICMP
│   │   → Error reporting and diagnostics (e.g., ping)
│   │
│   └── ARP(Address Resolution Protocol)
│       → Converts IP → MAC (local communication)
│
└── 🔌 Data Link Layer (Local delivery)
    │
    ├── Ethernet
    │   → Wired LAN communication using MAC addresses
    │
    └── Wi-Fi
        → Wireless LAN communication

## ⚡ 1-Minute Revision Hooks
- HTTP → web, HTTPS → secure web
- FTP → old, FTPS → secure FTP, SFTP → SSH-based
- SMTP → send mail, IMAP/POP3 → receive
- TCP → reliable, UDP → fast
- DNS → name → IP, DHCP → gives IP
- IP → global routing, ARP → local mapping
```
