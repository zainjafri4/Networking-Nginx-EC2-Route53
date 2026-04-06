# Networking — AWS & DNS in Practice

<div align="center">

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Route53](https://img.shields.io/badge/Route_53-DNS-orange?style=for-the-badge&logo=amazon-aws)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

**Networking concepts applied in practice — from DNS fundamentals to deploying a live web server behind a custom domain on AWS.**

</div>

---

## Project

### Host NGINX on EC2 with a Custom Domain (Route 53)

> **Pattern:** Public web server behind DNS — the foundation of every internet-facing deployment.

**What was built:**
- Ubuntu EC2 instance with NGINX installed and running
- Elastic IP allocated and associated to keep a consistent public IPv4
- Route 53 hosted zone with an A record pointing the root domain to the Elastic IP
- Verified end-to-end: domain resolves to the server, NGINX serves the page

**Architecture:**

```
Browser → DNS query → Route 53 (A record)
                            │
                            ▼ Elastic IP
                       EC2 (Ubuntu)
                       NGINX :80
```

**Services used:** `EC2 (Ubuntu)` `Elastic IP` `Route 53` `NGINX` `DNS`

**Key concepts:**
- Elastic IP prevents the DNS record from breaking after EC2 stop/start
- A record at the apex (root) domain — not a subdomain
- Validated with both browser and `nslookup`/`curl` CLI

📄 [Full step-by-step guide](projects/Host%20NGINX%20on%20EC2%20with%20a%20Custom%20Domain.md)

---

## Reference

📖 [Networking Reference Guide](networking-reference.md) — covers TCP/IP, OSI model, DNS hierarchy, subnetting, CIDR, NAT, routing, and cloud-native networking concepts.

**Topics covered:**

| Area | Topics |
|------|--------|
| Fundamentals | LAN/WAN, networking devices, IP vs MAC, ports & protocols |
| Transport | TCP vs UDP — connection model, use cases, guarantees |
| OSI & TCP/IP | All 7 OSI layers with sender/receiver walkthrough |
| DNS | Records (A, AAAA, CNAME, MX, TXT, NS), resolution process, tools |
| Routing | Static vs dynamic, OSPF, BGP |
| Subnetting | CIDR notation, subnet masks |
| NAT | Static, Dynamic, PAT — how private networks reach the internet |
| Troubleshooting | ping, traceroute, nslookup, dig |
| Cloud networking | VPC, subnets, gateways |

---

## Repository Structure

```
networking/
├── README.md                                          ← you are here
├── networking-reference.md                            ← reference guide
└── projects/
    ├── Host NGINX on EC2 with a Custom Domain.md     ← Project
    └── screenshots/
```

---

<div align="center">

Built by [Zain Raza Jafri](https://linkedin.com/in/zainjafri4) · [GitHub](https://github.com/zainjafri4)

</div>
