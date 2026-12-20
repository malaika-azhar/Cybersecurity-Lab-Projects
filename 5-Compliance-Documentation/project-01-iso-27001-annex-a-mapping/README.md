<div align="center">

# 📋 ISO 27001 Annex A Control Mapping

**Project 01 — Compliance Documentation Portfolio**

Mapping My Lab Work to ISO/IEC 27001:2022 Annex A

![ISO 27001](https://img.shields.io/badge/ISO%2FIEC-27001%3A2022-1F3A6E?style=for-the-badge)
![Annex A](https://img.shields.io/badge/Annex_A-93_controls-2C3E70?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Documentation_Exercise-B9770E?style=for-the-badge)
![Repos](https://img.shields.io/badge/Evidence-6_repos-117864?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

A desk-based mapping exercise. I took the security work from my own GitHub labs and matched it to the ISO/IEC 27001:2022 Annex A controls it relates to. Every row links to the exact lab folder that holds the proof, and every limit of the mapping is written down.

</div>

---

## 📑 Table of Contents

1. [At a Glance](#at-a-glance)
2. [Project Background](#project-background)
3. [Environment](#environment)
4. [Mapping Path](#mapping-path)
5. [Module 1 — Understand the Standard](#module-1)
6. [Module 2 — Organizational and People Controls (5.x, 6.x)](#module-2)
7. [Module 3 — Technological Controls (8.x)](#module-3)
8. [Mapping Summary](#mapping-summary)
9. [Coverage Snapshot](#coverage-snapshot)
10. [Challenges & Fixes](#challenges-fixes)
11. [Scope & Limitations](#scope-limitations)
12. [What I Learned](#what-i-learned)
13. [Skills Demonstrated](#skills-demonstrated)
14. [Evidence Index](#evidence-index)
15. [Repo Structure](#repo-structure)

---

<a id="at-a-glance"></a>
## 📊 At a Glance

| 🎯 Controls Mapped | 📚 Repos Used | 🔗 Lab Folders Linked | 💰 Cost |
|:---:|:---:|:---:|:---:|
| **25 of 93** | **6** | **32** | **$0** |

---

<a id="project-background"></a>
## 📖 Project Background

ISO/IEC 27001 is the international standard for an information security management system (ISMS). Its Annex A lists 93 controls. A company picks the controls that fit its risks, records the choice in a Statement of Applicability, and shows evidence that each control works.

Compliance preparation is mostly this skill: take a control, then find what proves it. In my other projects I built and tested things. In this one I read the controls and **found the proof I already had**.

- **Module 1:** Learn how Annex A is organised and which themes my labs can touch.
- **Module 2:** Map organizational (5.x) and people (6.x) controls to my lab evidence.
- **Module 3:** Map technological controls (8.x) to my lab evidence, including my Burp Suite and OWASP ZAP web testing labs.

> [!NOTE]
> The evidence is not new work. Every row points to a lab I had already finished and documented in my other repos. A control that needs a policy, a risk assessment or management sign-off cannot be shown by a lab, so those controls are left out and listed under Limitations.

> [!IMPORTANT]
> This is a **mapping exercise only**. I did not build, run or audit an ISMS, and nothing here is certified.

---

<a id="environment"></a>
## 🖧 Environment

| Item | Value |
|---|---|
| **Standard** | ISO/IEC 27001:2022, Annex A (93 controls in 4 themes) |
| **Method** | Desk-based mapping of existing lab evidence |
| **Evidence sources** | My GitHub repos: Cybersecurity, Azure, Linux, Cisco, Tier-2 support and Customer Tech Support |
| **Scope** | My own lab work only. No company systems |
| **Work Date** | Dec 20, 2026 |

---

<a id="mapping-path"></a>
## 🗺️ Mapping Path

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    A["📘 Annex A<br/>93 controls"]:::std --> B["🧪 My lab work<br/>6 repos"]:::labs
    B --> C["🔗 Match activity<br/>to control"]:::map
    C --> D["📁 Link the lab folder<br/>as evidence"]:::ok
    classDef std fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef labs fill:#B9770E,stroke:#6E4409,stroke-width:2px,color:#FFFFFF
    classDef map fill:#117864,stroke:#083D33,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>The diagram shows the method, it is not a screenshot.</em></p>

---

<a id="module-1"></a>
## 🔵 Module 1 — Understand the Standard

**Objective:** Know how Annex A is built, so each lab is matched to the right theme.

Annex A of ISO/IEC 27001:2022 has **93 controls in four themes**:

| Theme | Numbers | Controls | What it covers | Can a lab show it? |
|---|---|:---:|---|---|
| Organizational | 5.1 to 5.37 | 37 | Policies, access, incidents, suppliers | Partly |
| People | 6.1 to 6.8 | 8 | Screening, awareness, remote work, event reporting | Barely (one control) |
| Physical | 7.1 to 7.14 | 14 | Premises, equipment, secure areas | No |
| Technological | 8.1 to 8.34 | 34 | Configuration, logging, network, crypto | Yes, mostly |

🎯 **Result:** My labs are technical, so the proof falls in the **Technological** theme and part of the **Organizational** theme. People controls need HR processes and Physical controls need real premises, so I mapped only one People control (6.8, event reporting), which my support escalation script shows.

---

<a id="module-2"></a>
## 🟣 Module 2 — Organizational and People Controls (5.x, 6.x)

**Objective:** Map access, incident, procedure and event-reporting controls to my labs.

| # | Control | What I did in my labs | Evidence |
|:---:|---|---|---|
| 1 | **5.7** Threat intelligence | Enriched alerts with URLhaus threat data | [Cyber P-07](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-07-threat-intelligence-enrichment-and-vulnerability-assessment) |
| 2 | **5.14** Information transfer | Audited the SPF, DKIM and DMARC setup of 10 domains and 4 real email headers | [Tier-2 Project 2](https://github.com/malaika-azhar/Real-World-Tier2-Support-Projects/tree/main/Project-2-Live-Email-Security-Audit) |
| 3 | **5.15** Access control | Entra ID users and groups with Azure RBAC role assignments | [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac) |
| 4 | **5.16** Identity management | Entra ID users and groups, and Linux user accounts | [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac), [Linux lab05](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab05-users-offboarding) |
| 5 | **5.17** Authentication information | Wrote a password reset guide that verifies identity first, warns never to share verification codes and advises turning on a second sign-in step | [Support 04](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio/tree/main/04-Solution-guides) |
| 6 | **5.18** Access rights | Role assignments in Azure, and access removal during Linux offboarding | [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac), [Linux lab05](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab05-users-offboarding) |
| 7 | **5.24** Incident management planning and preparation | Used the NIST SP 800-61 phases to structure incident write-ups | [Cyber P-12](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-12-insider-threat-detection-system), [Cyber P-13](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-13-soc-redvsblue-capstone) |
| 8 | **5.25** Assessment and decision on information security events | Triaged SIEM alerts and marked them true or false positive | [Cyber P-06 (foundational)](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/1-Foundational-Projects/project-06-siem-alert-triage) |
| 9 | **5.26** Response to information security incidents | Containment and eradication steps in the SOC capstone | [Cyber P-13](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-13-soc-redvsblue-capstone) |
| 10 | **5.28** Collection of evidence | Disk imaging (E01) with hash verification | [Cyber P-15](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-15-dfir-disk-imaging) |
| 11 | **5.37** Documented operating procedures | Wrote step-by-step solution guides, troubleshooting flowcharts and escalation scripts for common support issues | [Support 03](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio/tree/main/03-Troubleshooting-flowcharts), [Support 04](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio/tree/main/04-Solution-guides), [Support 05](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio/tree/main/05-Escalation-scripts) |
| 12 | **6.8** Information security event reporting | Wrote an escalation script that sends suspicious sign-ins (unfamiliar address, device or country) to the Security team instead of fixing them at Tier 1 | [Support 05](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio/tree/main/05-Escalation-scripts) |

🎯 **Result:** 11 organizational controls and 1 people control mapped, covering access, authentication, incident handling, evidence collection, documented procedures and event reporting.

---

<a id="module-3"></a>
## 🟢 Module 3 — Technological Controls (8.x)

**Objective:** Map configuration, logging, network and cryptography controls to my labs.

| # | Control | What I did in my labs | Evidence |
|:---:|---|---|---|
| 13 | **8.2** Privileged access rights | Custom Azure role built on least privilege | [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac) |
| 14 | **8.3** Information access restriction | Storage account firewall and SAS tokens that work, then expire. I also tested the opposite case: an admin panel that anyone could open without logging in | [Azure 03](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/03-azure-storage-services), [Burp lab (broken access control)](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/4-Offensive-Security/project-01-burp-suite-owasp-top10-testing) |
| 15 | **8.5** Secure authentication | SSH key-only login. A test user went through a Microsoft Authenticator sign-in, but I did not create an MFA policy. I also tested a login flow where the server never checked the 2FA step (2FA bypass) | [Linux lab03](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab03-ssh-firewall-patching), [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac), [Burp lab (2FA bypass)](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/4-Offensive-Security/project-01-burp-suite-owasp-top10-testing) |
| 16 | **8.8** Management of technical vulnerabilities | Nmap vulnerability assessment and OpenSSH patch cycle (high-severity findings from 3 to 0 on re-scan), plus an OWASP ZAP scan of a local practice app (3 alerts: CSP header not set, CORS wildcard, informational) | [Cyber P-07](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-07-threat-intelligence-enrichment-and-vulnerability-assessment), [Cyber P-09 (foundational)](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/1-Foundational-Projects/project-09-vulnerability-assessment-report), [ZAP scan](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/4-Offensive-Security/project-02-owasp-zap-automated-scan) |
| 17 | **8.9** Configuration management | SSH hardening, ufw, fail2ban and unattended upgrades on Linux. Azure Policy and resource locks in Azure | [Linux lab03](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab03-ssh-firewall-patching), [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac) |
| 18 | **8.13** Information backup | Backup and restore with SHA-256 checksum verification | [Linux lab01](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab01-backup-restore) |
| 19 | **8.14** Redundancy of information processing facilities | Azure Standard Load Balancer and HSRP gateway failover | [Azure 06](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/06-load-balancer), [Cisco 10 HSRP](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/01-Networking/10-HSRP-redundancy-failover) |
| 20 | **8.15** Logging | Windows Event ID 4625 and 4624 analysis, and Azure Log Analytics | [Cyber P-14](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-14-windows-event-log-analysis), [Azure 05](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/05-azure-monitor-log-analytics) |
| 21 | **8.16** Monitoring activities | Suricata rules, SSH brute-force detection, Azure Monitor alert rules and uptime monitoring | [Cyber P-05](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-05-suricata-custom-rule-detection-lab), [Cyber P-06](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/3-Blue-Team-Defense-Projects/project-06-ssh-bruteforce-detection-lab), [Azure 05](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/05-azure-monitor-log-analytics), [Linux lab06](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab06-monitoring) |
| 22 | **8.20** Networks security | Azure NSGs, Cisco AAA, extended and standard ACLs, port security and site-to-site IPsec VPN | [Azure 02](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/02-azure-virtual-networking), [Cisco AAA](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/02-Network-Security/01-AAA_Local_Authentication), [Cisco ACL](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/02-Network-Security/02-Extended_ACL_Telnet_Ping_Control), [Cisco IPsec](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/02-Network-Security/03-IPsec_VPN_Site_to_Site), [Cisco Port Security](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/02-Network-Security/04-Port_Security_STP_Loop_Prevention) |
| 23 | **8.22** Segregation of networks | VLAN segmentation with inter-VLAN routing, and Azure virtual network subnets | [Cyber P-10 (foundational)](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/1-Foundational-Projects/project-10-vlan-segmentation-intervlan-routing), [Cisco 03](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio/tree/main/01-Networking/03-Enterprise-network-vlan-intervlan-routing), [Azure 02](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/02-azure-virtual-networking) |
| 24 | **8.24** Use of cryptography | Nginx TLS configuration and secrets stored in Azure Key Vault | [Linux lab02](https://github.com/malaika-azhar/Linux-SysAdmin-Labs/tree/main/lab02-nginx-tls), [Azure 04](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering/tree/main/Azure/04-entra-id-rbac) |
| 25 | **8.29** Security testing in development and acceptance | Manual web application testing with Burp Suite (SQL injection login bypass, reflected XSS, broken access control, 2FA bypass) on PortSwigger labs, and an automated OWASP ZAP scan of a local practice app | [Burp lab](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/4-Offensive-Security/project-01-burp-suite-owasp-top10-testing), [ZAP scan](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects/tree/main/4-Offensive-Security/project-02-owasp-zap-automated-scan) |

🎯 **Result:** 13 technological controls mapped. This is the strongest theme, because logging, monitoring, backup, network, crypto and security testing are exactly what my labs do.

---

<a id="mapping-summary"></a>
## 📝 Mapping Summary

| Theme | Controls mapped | Strongest evidence |
|---|:---:|---|
| Organizational (5.x) | 11 | Disk imaging, RBAC, email audit, support procedures |
| People (6.x) | 1 | Security event escalation script |
| Technological (8.x) | 13 | Logging, monitoring, backup, network, crypto, security testing |
| **Total** | **25** | |

### 🧾 What the Evidence Proves

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    S["📋 This mapping"]:::c1 --> P1["✅ Proven<br/>I did the technical activity<br/>in a test environment"]:::ok
    S --> N1["❌ Not proven<br/>a control is implemented<br/>or effective in a company"]:::bad
    S --> N2["❌ Not proven<br/>policy, risk assessment<br/>or audit evidence"]:::bad
    classDef c1 fill:#117864,stroke:#083D33,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    classDef bad fill:#943126,stroke:#571C16,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```

---

<a id="coverage-snapshot"></a>
## 🌟 Coverage Snapshot

| 🛡️ Theme | Controls in theme | Mapped | Share | Detail |
|---|:---:|:---:|:---:|---|
| Organizational | 37 | 11 | 30% | Access, authentication, incidents, evidence, procedures |
| People | 8 | 1 | 13% | Only event reporting. The rest needs HR processes |
| Physical | 14 | 0 | 0% | Needs real premises. Not covered |
| Technological | 34 | 13 | 38% | Logging, monitoring, backup, network, crypto, security testing |
| **Annex A total** | **93** | **25** | **27%** | |

---

<a id="challenges-fixes"></a>
## ⚠️ Challenges & Fixes

| ❌ Challenge | ✅ Fix |
|---|---|
| Many controls are about policy and management, which a lab cannot show | Mapped only controls with real lab evidence and listed the rest as not covered |
| One lab can relate to several controls (for example Azure 04 touches access, privilege, configuration and crypto) | Listed the lab under each control it supports and kept each row about one activity |
| Control numbers changed between the 2013 and 2022 versions of the standard | Used only the 2022 numbering and checked each control name against public Annex A lists |
| It is easy to match a control by its name alone | Opened each lab folder and linked the folder that holds the proof, not just the repo |
| My Burp lab on unprotected admin functionality is **broken access control**, not IDOR, so I mapped it as access-restriction testing and did not use the word IDOR | Read the lab description and the steps I took (hidden path found in robots.txt, no login check) before choosing the control |
| One first match did not fit. The insider-threat lab (Cyber P-12) is about finding and recovering exfiltrated content, not about containing an incident | Used the SOC capstone (Cyber P-13) for response, where containment and eradication are covered |

---

<a id="scope-limitations"></a>
## 🚧 Scope & Limitations

- **Mapping only:** No ISMS was built, run or audited. Nothing here is certified or audited.
- **Test environments:** All labs ran on small setups, not in production.
- **No policy evidence:** Controls that need documented policies, a risk assessment, supplier checks or management approval are not covered.
- **No Statement of Applicability:** I did not decide which controls apply to a company, because I have no company and no risk assessment.
- **MFA is only partly shown:** In my Azure lab a test user went through a Microsoft Authenticator sign-in, but I did not create an MFA policy. Conditional Access, Privileged Identity Management and access reviews were not tested.
- **A row is a link, not a claim of full implementation:** Each row shows the lab activity that relates to a control. It does not claim the whole control is in place across an organization.
- **Control wording:** Names and numbers follow ISO/IEC 27001:2022 Annex A, checked against public Annex A lists. The standard itself is paid, so check wording against the official text.
- **Offensive Security labs:** The Burp labs ran on PortSwigger training targets and the ZAP scan ran on a local Juice Shop. They show security testing skill, not a company's secure development process,. The ZAP fixes were recommended, not applied.
- **Testing is not implementing:** For 8.3 and 8.5 the Burp labs show how a missing control looks from the attacker side. They do not show me building that control.
- **Support portfolio is simulated:** The Customer Tech Support projects are simulated tickets, written guides and scripts, not a real helpdesk, so they support documentation and procedure controls only.
- **Evidence is read from my own repos:** I did not re-run the labs for this project.

These gaps are marked in the project instead of being hidden, so the mapping shows what was actually done.

---

<a id="what-i-learned"></a>
## 🧠 What I Learned

- **Annex A is a menu, not a checklist.** A company chooses controls based on its risks and records the choice in a Statement of Applicability.
- **Evidence matters more than claims.** A control is only credible when there is something to point at, and a folder link beats a claim.
- **One activity supports many controls.** Logging alone supports 8.15, 8.16 and the incident controls in 5.24 to 5.28.
- **Be exact about what a row shows.** A row that says "I did this activity, here is the folder" is more useful to an auditor than a stretched claim.
- **A lab is not a compliance programme.** Real compliance also needs policy, risk assessment, training and regular review.
- **Read the lab before using it.** My first match for one control did not fit once I opened the folder, so I changed it.

---

<a id="skills-demonstrated"></a>
## 🛠️ Skills Demonstrated

- Reading ISO/IEC 27001:2022 Annex A and its four-theme structure
- Mapping technical work to security controls
- Linking each claim to a specific piece of evidence
- Using NIST SP 800-61 and MITRE ATT&CK alongside ISO controls
- Writing compliance-style documentation with clear scope and limits
- Separating what was proven from what was not tested

---

<a id="evidence-index"></a>
## 🔗 Evidence Index

| Repo | Folders used | Controls supported |
|---|---|---|
| [Cybersecurity-Lab-Projects](https://github.com/malaika-azhar/Cybersecurity-Lab-Projects) | Foundational P-06, P-09, P-10. Blue Team Defense P-05, P-06, P-07, P-12, P-13, P-14, P-15. Offensive Security P-01 (Burp) and P-02 (ZAP) | 5.7, 5.24, 5.25, 5.26, 5.28, 8.3, 8.5, 8.8, 8.15, 8.16, 8.22, 8.29 |
| [Cloud-Infrastructure-Engineering](https://github.com/malaika-azhar/Cloud-Infrastructure-Engineering) | Azure 02, 03, 04, 05, 06 | 5.15, 5.16, 5.18, 8.2, 8.3, 8.5, 8.9, 8.14, 8.15, 8.16, 8.20, 8.22, 8.24 |
| [Linux-SysAdmin-Labs](https://github.com/malaika-azhar/Linux-SysAdmin-Labs) | lab01, lab02, lab03, lab05, lab06 | 5.16, 5.18, 8.5, 8.9, 8.13, 8.16, 8.24 |
| [Cisco-Networking-Lab-Portfolio](https://github.com/malaika-azhar/Cisco-Networking-Lab-Portfolio) | 01-Networking 03 and 10. 02-Network-Security 01 to 04 | 8.14, 8.20, 8.22 |
| [Customer-Tech-Support-Portfolio](https://github.com/malaika-azhar/Customer-Tech-Support-Portfolio) | Flowcharts, Solution guides, Escalation scripts | 5.17, 5.37, 6.8 |
| [Real-World-Tier2-Support-Projects](https://github.com/malaika-azhar/Real-World-Tier2-Support-Projects) | Project 2 (Email Security Audit) | 5.14 |

---

<a id="repo-structure"></a>
## 📁 Repo Structure

```text
Cybersecurity-Lab-Projects/
`-- 5-Compliance-Documentation/
    `-- project-01-iso-27001-annex-a-mapping/
        `-- README.md
```

<div align="center">

📘 **[ISO/IEC 27001:2022](https://www.iso.org/standard/27001)** · 🧾 **[NIST SP 800-61](https://csrc.nist.gov/pubs/sp/800/61/r2/final)** · 🛡️ **[MITRE ATT&CK](https://attack.mitre.org)**

</div>
