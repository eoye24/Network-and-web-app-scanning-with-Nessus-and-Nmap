# Vulnerability Assessment

**Vulnerability assessment** is a systematic process of identifying, classifying, and prioritizing security weaknesses in computer systems, applications, and networks before they can be exploited by cybercriminals.

## 1. Footprinting / Reconnaissance / Information Gathering
This is the **first step** and is of two types:

### Passive Scanning
Observes existing data flows (e.g., packet headers, protocols, service banners) to infer:
- Operating systems
- Open ports
- Running services
- Known vulnerabilities

*Non-intrusive; no packets sent.*

**Tools/Commands**:  
`dnsrecon`, `dig`, `whois`, `host`, `spiderfoot`, `recon-ng`, `wafwoof`, `wapiti`

---

### Active Scanning
Proactively sends packets to detect:
- Open ports
- Services & versions
- Exploitable flaws

*May disrupt services or trigger alerts.*

**Tools/Commands**:  
`nmap`, `nessus`, `openvas`, `zenmap`, `open port`, `service version`, `host info`, `ip add`, `dns reco`, `mx record`

> **Requires client permission** — activities are logged and can be illegal without consent.

---

**Active scanning complements passive methods** for accurate risk prioritization and comprehensive security assessment.
