<div align="center">

# 🛡️ Offensive Security Portfolio

**Module 4 — Cybersecurity Lab Projects**

Manual Web Testing (Burp Suite) · Automated Scanning (OWASP ZAP)

![Burp Suite](https://img.shields.io/badge/Burp_Suite-Community-FF6633?style=for-the-badge)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-2.17.1-00549E?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/PortSwigger-Web_Security_Academy-0D1B2A?style=for-the-badge)
![OWASP](https://img.shields.io/badge/OWASP-Top_10-000000?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

Two projects that look at web application security from the attacker's side: one **by hand** with Burp Suite, one **by tool** with OWASP ZAP. Every result has a screenshot, every limit is written down, and all testing stayed on practice targets.

</div>

---

## 📑 Table of Contents

1. [At a Glance](#at-a-glance)
2. [Overview](#overview)
3. [Projects](#projects)
4. [Manual vs Automated](#manual-vs-automated)
5. [What Was Found](#what-was-found)
6. [Tools and Targets](#tools-and-targets)
7. [Skills Demonstrated](#skills-demonstrated)
8. [Scope & Limitations](#scope-limitations)
9. [Repo Structure](#repo-structure)

---

<a id="at-a-glance"></a>
## 📊 At a Glance

| 🧩 Projects | 🧪 Burp Labs Solved | 🕷️ ZAP Scans | 🚩 ZAP Alerts | 🖼️ Screenshots | 💰 Cost |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **2** | **4 / 4** | **1** | **3** | **30** | **$0** |

---

<a id="overview"></a>
## 📖 Overview

Defensive projects in this repo show how I detect and investigate attacks. This module shows the other side: how web application flaws are found and exploited, so I understand what the defenders are looking for.

- **Project 01** is hands-on. I intercept requests with Burp Suite and exploit four common flaw types on PortSwigger's own training labs.
- **Project 02** is automated. I let OWASP ZAP crawl and scan a practice app and then read and explain what it reports.

> [!IMPORTANT]
> All testing ran only on targets built for practice: PortSwigger Web Security Academy labs and a local copy of OWASP Juice Shop on my own PC. No other website was tested or scanned.

---

<a id="projects"></a>
## 🧩 Projects

| # | Project | Method | Target | Result | Links |
|:---:|---|---|---|---|---|
| 01 | **Burp Suite: OWASP Top 10 Testing** | Manual testing with an interception proxy | PortSwigger Web Security Academy (4 Apprentice labs) | 4 of 4 labs solved, each exploit backed by Burp proxy history | [README](project-01-burp-suite-owasp-top10-testing/README.md) · [Index](project-01-burp-suite-owasp-top10-testing/BURP-INDEX.md) |
| 02 | **OWASP ZAP: Automated Scan** | Automated crawl and passive scan | Local OWASP Juice Shop 20.5.0 | 3 alerts: 2 Medium, 1 Informational, each with a recommended fix | [README](project-02-owasp-zap-automated-scan/README.md) · [Index](project-02-owasp-zap-automated-scan/ZAP-INDEX.md) |

---

<a id="manual-vs-automated"></a>
## ⚖️ Manual vs Automated

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    W["🌐 Web application"]:::t --> M["🕷️ Project 01<br/>Burp Suite, by hand"]:::m
    W --> A["🤖 Project 02<br/>OWASP ZAP, automated"]:::a
    M --> MR["Exploit one flaw end to end<br/>raw request and response as proof"]:::r
    A --> AR["Cover more ground fast<br/>read alerts and judge them"]:::r
    classDef t fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef m fill:#76448A,stroke:#432752,stroke-width:2px,color:#FFFFFF
    classDef a fill:#B9770E,stroke:#6E4409,stroke-width:2px,color:#FFFFFF
    classDef r fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>The diagram shows the idea, it is not a screenshot.</em></p>

| | Burp Suite (Project 01) | OWASP ZAP (Project 02) |
|---|---|---|
| **Approach** | I send and read every request myself | The tool crawls and checks the app |
| **Strength** | Shows exactly why an exploit works | Covers many pages quickly |
| **Weakness** | Slow, one flaw at a time | Reports more general issues and needs a human to judge them |
| **Output** | Solved labs with proxy history proof | Alerts with risk, evidence and fix |

---

<a id="what-was-found"></a>
## 🚩 What Was Found

### Project 01 — Four exploited flaw types

| Flaw | Lab | Technique | Fix in one line |
|---|---|---|---|
| SQL injection | Login bypass | `administrator'--` in the username field | Use parameterized queries |
| Cross-site scripting | Reflected XSS, nothing encoded | `<script>alert(1)</script>` in the search box | Encode output and add a Content-Security-Policy header |
| Broken access control | Unprotected admin functionality | Hidden path found in `robots.txt`, panel opened with no login | Check authorization on the server for every admin page |
| Authentication | 2FA simple bypass | Changed the URL from `/login2` to `/my-account` | Store on the server that 2FA passed and check it on every page |

### Project 02 — Three ZAP alerts

| Alert | Risk | Fix in one line |
|---|:---:|---|
| CSP Header Not Set | 🟠 Medium | Send a `Content-Security-Policy` header |
| Cross-Domain Misconfiguration | 🟠 Medium | Replace `Access-Control-Allow-Origin: *` with an origin allowlist |
| Modern Web Application | 🔵 Informational | None. It tells the scanner to use a JavaScript-aware spider |

> [!NOTE]
> Fixes are recommendations only. I did not apply them or re-test.

---

<a id="tools-and-targets"></a>
## 🖧 Tools and Targets

| Item | Project 01 | Project 02 |
|---|---|---|
| **Tool** | Burp Suite Community v2026.12.4 | OWASP ZAP 2.17.1, Standard Mode |
| **Browser** | Burp's built-in Chromium | Firefox Headless (Client Spider) |
| **Target** | PortSwigger Web Security Academy | OWASP Juice Shop 20.5.0 on `localhost:3000` |
| **Runtime** | Online labs | Node.js v24.24.0 on Windows, no Docker |
| **Level** | Apprentice | ZAP Dev Standard scan policy |
| **Screenshots** | 21 | 9 |

---

<a id="skills-demonstrated"></a>
## 🛠️ Skills Demonstrated

- Manual web application testing with Burp Suite as an interception proxy
- Exploiting SQL injection, reflected XSS, broken access control and a 2FA bypass
- Reading raw HTTP requests and responses in Burp's Proxy history
- Reconnaissance with `robots.txt`
- Running an automated scan with OWASP ZAP and reading alerts (risk, confidence, CWE, evidence)
- Running a practice web app locally with Node.js
- Explaining findings and recommending fixes
- Keeping all testing inside an authorized, practice-only scope
- Documenting limits and separating proven results from notes

---

<a id="scope-limitations"></a>
## 🚧 Scope & Limitations

- **Practice targets only:** PortSwigger labs and a local Juice Shop. Results say little about real-world websites.
- **Apprentice level:** Project 01 covers one entry-level lab per flaw type. Practitioner and Expert labs are a next step, not covered here.
- **One ZAP run:** Project 02 is one scan with default settings. It reported no SQL injection or XSS alerts even though Juice Shop has such bugs by design, so the result must not be read as "the app is safe".
- **Burp Community only:** No Burp Suite Professional features were used.
- **Fixes are untested:** Recommended fixes come from general security knowledge. They were not applied or re-tested.
- **No other testing:** No network, mobile or cloud penetration testing is part of this module.

These gaps are marked in the projects instead of being hidden, so the results show what was actually proven.

---

<a id="repo-structure"></a>
## 📁 Repo Structure

```text
4-Offensive-Security/
|-- README.md
|-- project-01-burp-suite-owasp-top10-testing/
|   |-- README.md
|   |-- BURP-INDEX.md
|   `-- screenshots/        (21 files)
`-- project-02-owasp-zap-automated-scan/
    |-- README.md
    |-- ZAP-INDEX.md
    `-- screenshots/        (9 files)
```

<div align="center">

🕷️ **[Burp Suite](https://portswigger.net/burp)** · 🕷️ **[OWASP ZAP](https://www.zaproxy.org)** · 🎓 **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** · 🧃 **[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)**

</div>
