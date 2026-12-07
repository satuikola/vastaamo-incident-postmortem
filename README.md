
**🌐 Languages:**  
🇬🇧 English | 🇫🇮 [Suomi](README.fi.md)

## 📘 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Timeline of Events](#2-timeline-of-events)
3. [Root Cause Analysis (RCA)](#3-root-cause-analysis-rca)
4. [MITRE ATTCK Mapping](#4-mitre-attck-mapping)
5. [Attack Path Diagram](#5-attack-path-diagram)
6. [Defensive Failures](#6-defensive-failures)
7. [Recommended Technical Controls](#7-recommended-technical-controls)
8. [SOC & Blue Team Lessons Learned](#8-soc--blue-team-lessons-learned)
9. [Business Impact](#9-business-impact)
10. [Current Status (2025–2026)](#10-current-status-2025-2026)
11. [Contact](#11-contact)


# Vastaamo Data Breach — Incident Post-Mortem Report  
### Technical Case Study — Satu Ikola  
*(Updated to reflect legal and investigative developments through 2026)*

---

## 📝 Vastaamo Case Summary

<p align="center">
  <img 
    src="https://raw.githubusercontent.com/SatuIkola/vastaamo-incident-postmortem/main/images/vastaamo_banner_900x300.png"
    width="750"
    alt="Vastaamo Case Summary Banner">
</p>

<p align="center">
  🇫🇮 <a href="README.fi.md">Read in Finnish</a>
  &nbsp;•&nbsp;
  🇬🇧 <a href="README.md">Read in English</a>
</p>

---

## **1. Executive Summary**

The Vastaamo breach (2017–2020) is one of the most severe privacy incidents in Finland’s history.  
A publicly exposed MySQL database, passwordless administrative accounts, lack of monitoring, and unencrypted psychotherapy notes enabled attackers to access, exfiltrate, and eventually leak sensitive data of **over 33,000 patients**.

**Key outcomes:**
- Company bankruptcy (2021)
- €608,000 GDPR administrative fine
- Direct extortion attempts targeting patients
- Former CEO data protection crime charge: district court conviction was overturned by the Court of Appeal (2025)
- Helsinki Court of Appeal sentenced Aleksanteri Kivimäki (26 Feb 2026) to 6 years and 11 months of imprisonment (not legally final)

This report analyzes the breach from a SOC / Blue Team perspective, provides a MITRE ATT&CK mapping, highlights defensive failures, and documents current legal developments.

---

## **2. Timeline of Events**

### **2017-11 — Port 3306 opened**
MySQL database port opened for maintenance and left exposed for **~16 months**.

### **2017-12 — First unauthorized login**
Attacker gains access using weak credentials:
- `username: vastaamo`
- `password: zuukka66`
- `root` account had **no password**

### **2018-11 — 1GB data exfiltrated**
~1GB of patient data transferred to an external VPN.  
Due to missing logging, the event was never detected.

### **2019-03-13 — Port closed**
After 16 months of exposure, the database port is finally closed.

### **2019-03-15 — Ransom attack**
Two days later, the database is wiped and a ransom note appears demanding cryptocurrency.

### **2020-09–10 — Blackmail & leak**
- Management receives new extortion messages  
- Full database is published on the dark web  
- Individual patients are directly targeted and blackmailed  

### 2024-04 - District Court sentence
Länsi-Uusimaa District Court sentenced Aleksanteri Kivimäki to 6 years and 3 months of imprisonment.

### 2025-09 - Released to await the Court of Appeal judgment
Kivimäki was released from pre-trial detention to await the Court of Appeal decision.

### 2026-02-26 - Court of Appeal judgment
Helsinki Court of Appeal increased the sentence to 6 years and 11 months.
The judgment is not legally final, and leave to appeal to the Supreme Court may be sought.

---

## **3. Root Cause Analysis (RCA)**

### **Security Misconfiguration**
- MySQL port 3306 publicly exposed  
- No firewall restrictions  
- Passwordless `root` account  

### **Weak Access Control**
- Weak static passwords  
- No MFA  
- Poor privileged account management  

### **Lack of Logging & Monitoring**
- 1GB exfiltration undetected  
- No SIEM correlation  
- No outbound anomaly detection  
- No alerts for unusual SQL activity  

### **Unencrypted Sensitive Data**
- Psychotherapy notes stored in plaintext  
- Clear GDPR violation  

### **Governance Failures**
- No clear cybersecurity ownership  
- No change management  
- No incident response plan  
- No risk assessments proportional to data sensitivity  

---

## **4. MITRE ATT&CK Mapping**

| Attack Phase        | Technique ID | Technique Name                          |
|---------------------|-------------|-----------------------------------------|
| Initial Access      | T1190       | Exploit Public-Facing Application       |
| Credential Access   | T1110       | Brute Force / Credential Guessing       |
| Privilege Escalation| T1068       | Exploitation for Privilege Escalation   |
| Defense Evasion     | T1070       | Log Deletion / Lack of Logging          |
| Collection          | T1005       | Data from Local System                  |
| Exfiltration        | T1041       | Exfiltration Over C2 Channel            |
| Impact              | T1486       | Data Encrypted / Destroyed for Impact   |

---

## **5. Attack Path Diagram**

```mermaid
graph TD
    A[Internet] -->|Port 3306 Open| B(MySQL Server)
    B -->|root / no password| C{Unauthorized Access}
    C --> D[Full Patient Database]
    D -->|1GB Exfiltration| E[Mylvan VPN Server]
    C --> F[Backdoors Installed]
    F --> G[Undetected Access for 12+ Months]
    G --> H[Database Deletion + Ransom Note]

    style B fill:#e8d7ff,stroke:#333,stroke-width:1px
    style C fill:#ff6666,stroke:#333,stroke-width:2px
    style H fill:#ff3333,stroke:#333,stroke-width:2px
```

---

## **6. Defensive Failures**

### **1. No SIEM or security monitoring**
- No anomaly detection  
- No mass-download alerts  
- No long-term intrusion detection  

### **2. No encryption**
Sensitive psychotherapy records were stored in plaintext → severe GDPR breach.

### **3. Identity & Access Management failures**
- Passwordless administrator account  
- Weak static passwords  
- No MFA  

### **4. Lack of risk management**
A critical production database was exposed to the internet for over a year without detection.

### **5. Poor change management**
Port 3306 was opened for maintenance and forgotten.  
No documentation, no ownership, no review process.

---

## **7. Recommended Technical Controls**

- Do not expose databases directly to the internet  
- Enforce MFA and strong password policies  
- Encrypt all sensitive data (at rest + in transit)  
- Deploy SIEM such as Microsoft Sentinel to detect:
  - Unusual SQL queries  
  - Large outbound transfers  
  - Impossible travel logins  
- Implement network segmentation  
- Apply least privilege principles across systems  

---

## 8. SOC & Blue Team Lessons Learned

### Potential detection opportunities with Microsoft Sentinel

With suitable log sources and detection rules, monitoring could help identify:

- Unusually large outbound data transfers
- Unusual database access or query patterns, if database audit logs are collected
- Suspicious sign-ins, if relevant authentication logs are available
- Signs of persistence or lateral movement, if relevant endpoint and network telemetry is available

### Potential detection opportunities with Microsoft Defender XDR

Depending on the deployed Defender products and available telemetry, potential opportunities include:

- Detecting suspicious processes or persistence mechanisms on supported endpoints monitored by Defender for Endpoint
- Identifying suspicious identity activity through integrated identity protection capabilities
- Correlating related alerts across integrated security products to support investigation

These are potential detection opportunities, not verified findings from the Vastaamo incident. Detection would depend on product coverage, logging, configuration, and detection rules. Deploying a security product alone does not guarantee detection.

> **Key lesson:** Secure configuration, strong access controls, appropriate logging, and a clear incident response process provide the foundation for effective security monitoring.

---

## **9. Business Impact**

- Bankruptcy (2021)
- €608,000 GDPR administrative fine
- Former CEO data protection crime charge: district court conviction was overturned by the Court of Appeal (2025)
- Over 33,000 victims were exposed to identity theft and severe privacy risks
- Long-term reputational and trust damage

---

## 10. Current Status (2025–2026)

### Key Recent Developments

- **September 2025:** Kivimäki was released from pre-trial detention pending the Court of Appeal's judgment.
- **26 February 2026:** The Helsinki Court of Appeal sentenced Kivimäki to 6 years and 11 months in prison for offences related to the Vastaamo breach. The court considered seven years an appropriate starting point but reduced the sentence because of settlement agreements.
- **2026:** Kivimäki failed to return to serve the remainder of his prison sentence and was placed on a wanted list.
- **13 July 2026:** The Supreme Court refused Kivimäki leave to appeal. The Court of Appeal's judgment became final.
- **9 November 2026:** A European Arrest Warrant for Kivimäki was executed in Barcelona.
- **December 2026:** Yle reported that Kivimäki had been surrendered to Finland from Spain following the execution of the European Arrest Warrant.

### Sources

- [Yle, 26 February 2026: Court of Appeal judgment](https://yle.fi/a/74-20211792)
- [Supreme Court of Finland, 13 July 2026: Application for leave to appeal refused](https://www.korkeinoikeus.fi/ajankohtaista/tiedote-ja-uutisarkisto/korkein-oikeus-hylkasi-valituslupahakemuksen-vastaamon-tietomurtoa-ja-sita-seuranneita-kiristysrikoksia-koskeneessa-asiassa/)
- [Yle: Kivimäki surrendered to Finland](https://yle.fi/uutiset/lyhyesti/74-20260369)
- [Yle, 18 December 2025: Former CEO's conviction overturned](https://yle.fi/a/74-20200364) (background source)

Updated: 7 December 2026

## **11. Contact**

**Satu Ikola**  
GitHub: https://github.com/SatuIkola  
LinkedIn: https://www.linkedin.com/in/satu-ikola

---


