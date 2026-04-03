# Raspberry Pi Gaming Firewall + SIEM

**Protect your PS5 from DDoS attacks with an inline Raspberry Pi firewall and real‑time security monitoring using the ELK stack.**

![Dashboard Screenshot](dashboard.png)

## 🚀 Overview

Online gaming, especially *Call of Duty: Warzone*, is vulnerable to DDoS attacks that cause lag, disconnections, and frustration. This project turns a **Raspberry Pi 4** into a dedicated inline firewall that sits between your router and PS5, filtering malicious traffic. All dropped packets are logged and visualised in a **Kibana dashboard** (SIEM), giving you full visibility into attack patterns.

## 🎯 Why I Built This

- **Learn hands‑on cybersecurity** – firewalls, iptables, DDoS mitigation, logging, and SIEM.
- **Protect my gaming** – reduce lag spikes and prevent booter attacks.
- **Portfolio project** – demonstrate practical skills in network security, Linux administration, and monitoring.

## 🏗️ Architecture

Internet → Modem/Router → Raspberry Pi (Firewall + SIEM) → PS5
│
└── Logstash → Elasticsearch → Kibana (Dashboard)


- **Pi interfaces**: `eth0` (WAN to router), `eth1` (LAN to PS5).
- **NAT & IP forwarding** routes traffic from PS5 to internet.
- **iptables rules** block common DDoS attacks (SYN floods, UDP floods, ICMP floods).
- **Rsyslog** forwards firewall logs to Logstash over UDP/5000.
- **ELK stack** (Elasticsearch, Logstash, Kibana) stores and visualises logs.

## 🛡️ Firewall Rules (iptables)

Key protections applied to the `FORWARD` chain:

| Attack Type | Mitigation Rule |
|-------------|----------------|
| SYN flood | `--connlimit-above 100` – limit new TCP connections per source IP |
| UDP flood | Rate‑limit to 5000 packets/second |
| ICMP flood | Rate‑limit to 1 packet/second (burst 5) |
| Invalid packets | Drop state `INVALID` |
| Gaming traffic | Prioritise UDP ports 3074-3075, 3478-3480, TCP 80/443 |

*Full rule list is in `iptables-rules.txt` (see repo).*

## 📊 SIEM Dashboard (Kibana)

The dashboard shows:

- **Line chart** – dropped packets over time (detects attack spikes)
- **Pie chart** – protocol breakdown (TCP vs. unknown traffic)
- **Table** – top attacker IPs (extracted via Logstash grok filter)

![Dashboard Screenshot](dashboard.png)

## 🧰 Technologies Used

- **Hardware**: Raspberry Pi 4 (4GB), USB‑to‑Ethernet adapter
- **OS**: Raspberry Pi OS Lite (64-bit, Debian Bookworm/Trixie)
- **Firewall**: iptables, netfilter-persistent
- **Logging**: rsyslog
- **SIEM**: Elasticsearch, Logstash, Kibana (Docker containers)
- **Automation** (planned): Ansible

## 📁 Repository Contents

- `README.md` – this file
- `dashboard.png` – screenshot of Kibana dashboard
- `iptables-rules.sh` – script to apply firewall rules
- `logstash.conf` – Logstash configuration (grok filter for src_ip)
- `docker-compose.yml` – ELK stack deployment
- `99-firewall.conf` – rsyslog forward rule

## 🚦 How to Run (Summary)

1. **Set static IP** on Pi (`10.0.0.200/24`).
2. **Enable IP forwarding** and **NAT**.
3. **Apply iptables rules** and save with `netfilter-persistent`.
4. **Deploy ELK stack** using Docker Compose.
5. **Configure rsyslog** to forward `FW_DROP_FWD` logs to Logstash.
6. **Create Kibana data view** (`firewall-logs-*`) and import dashboard.

Detailed steps are in the blog post (link below).

## 📈 Results

- **67% of dropped packets are TCP** – confirms SYN flood protection is actively working.
- **Top attacking IPs** identified (e.g., `44.234.158.170`).
- **PS5 internet stable** – no disconnections during gameplay after enabling established/related rule.
- **Real‑time visibility** into attacks that would otherwise go unnoticed.

## 🧠 Lessons Learned

- Always check that `systemd-networkd` and NetworkManager don't conflict (mask one).
- Use `established,related` rule to avoid blocking return traffic.
- Runtime fields in Kibana require `emit()` and null‑safe checks.
- Setting a static IP over SSH can lock you out – use a secondary IP or direct console.
- Docker containers need a few minutes to fully start before Kibana responds.

## 🔮 Future Improvements

- [ ] Automate entire deployment with Ansible
- [ ] Add Kibana alerts (email when drops exceed 1000/min)
- [ ] Integrate vulnerability scanner (OpenVAS) sending results to same SIEM
- [ ] Add Zeek NIDS for deeper packet inspection
- [ ] Create a public dashboard with nginx reverse proxy

## 📝 Related Blog Post / Demo

*Coming soon – link to video demo*

## 👤 Author

**Malcolm Anderson** – Cybersecurity student at Asher College  
[GitHub](https://github.com/SolAndrews) | [LinkedIn](https://www.linkedin.com/in/malcolm-anderson-738b44335)

## ⚖️ License

MIT – feel free to use and adapt.
