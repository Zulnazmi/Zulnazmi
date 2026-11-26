# Hi, I'm Zul 👋

Final-year **Network & Security** student at IIUM, interested in **security operations, network security and penetration testing**. I build things to understand how they break: security tools in Python, a tamper-evident ledger for my final year project, and home labs.

📌 **Looking for a 6-month internship, 22 Feb – 20 Aug 2027** (SOC, security engineering, network or penetration testing roles, Klang Valley).

## Final Year Project: [AmanahTrack](https://github.com/Zulnazmi/amanahtrack)
A donation integrity platform for mosques, built by a team of two around a Raspberry Pi 5 smart donation box. Shariah fund-spending rules are enforced by the ledger engine itself, and every record is sealed so tampering can be detected.

- **Tamper evidence:** ledger entries and alerts are sealed in a SHA-256 hash chain; verification names the exact entry that was changed
- **Device security:** the box signs events with HMAC-SHA256; each message carries a timestamp and one-time id, so captured messages cannot be replayed; the server re-checks photo hashes
- **Access control:** JWT auth, four roles, per-institution isolation, separation of duties, two-person approval for spending, login throttling
- **Evidence storage:** photos kept in private cloud storage (Cloudflare R2)
- **Stack:** Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL (Neon)/SQLite, Render, React Native (Expo), Raspberry Pi 5
- **Testing:** 211 automated tests, including tamper, replay and cross-tenant access cases
- **Deployment:** live on Render, with Neon PostgreSQL and private Cloudflare R2 storage
- **Status:** backend and Android app working; box sensor readings are simulated in the demo

## Security Tools
| Project | What it does |
|---|---|
| [port-scanner](https://github.com/Zulnazmi/port-scanner) | Multithreaded TCP port scanner with service detection and banner grabbing |
| [dir-enum](https://github.com/Zulnazmi/dir-enum) | Web directory/file enumerator with soft-404 detection and redirect reporting |
| [log-analyzer](https://github.com/Zulnazmi/log-analyzer) | Defensive SSH auth-log analyzer that detects brute force, password spraying and possible compromise |

All three are dependency-free Python, include unit tests, and are documented with usage and limitations.

## Certifications
- ✅ Cisco Networking Academy: **CCNA Enterprise Networking, Security, and Automation** (Feb 2026)
- ✅ Cisco Networking Academy: **CCNA Switching, Routing, and Wireless Essentials** (Feb 2026)

## Tech
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

## Working on now (Dec 2026)
- **SOC home lab:** Wazuh SIEM watching Windows and Linux machines, attacked from Kali, with detection write-ups
- **Network security lab:** pfSense firewall with segmented networks, firewall rules and a WireGuard VPN
- **Certifications:** Cisco Networking Academy Junior Cybersecurity Analyst path and Fortinet Certified Fundamentals (FCF) in Cybersecurity

## Ethics
All tools and testing are done only on systems I own or have explicit permission to test.
