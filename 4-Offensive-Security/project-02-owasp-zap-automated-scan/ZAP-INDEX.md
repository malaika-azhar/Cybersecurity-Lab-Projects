<a id="top"></a>
<div align="center">

# 🕷️ Project 02 — Index
### OWASP ZAP Automated Scan
**Project 02 — Offensive Security Portfolio**

![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-2.17.1-00549E?style=for-the-badge)
![Juice Shop](https://img.shields.io/badge/Target-OWASP_Juice_Shop-F9A825?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-24.24.0-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

**Quick guide to every step and screenshot in this project.**

### [📖 Open the full README](README.md)

</div>

---

<div align="center">

| 🧩 Modules | 🖼️ Screenshots | 🚩 Alerts |
|:---:|:---:|:---:|
| **3** | **9** | **3** |

</div>

<p align="center">🧩 <b>Lab:</b> OWASP ZAP · OWASP Juice Shop on <code>localhost:3000</code> · Node.js · Windows PC</p>

---

## 📑 Step Index

| # | Step | Module | Result | Evidence |
|:---:|---|:---:|---|:---:|
| 1 | Install and open ZAP | 🔵 Module 1 | ZAP 2.17.1 welcome screen | [Exhibit 1](#ex1) |
| 2 | First target `testphp.vulnweb.com` | 🔵 Module 1 | Connect timed out, nothing scanned | [Exhibit 2](#ex2) |
| 3 | Start Juice Shop with `npm start` | 🔵 Module 1 | Server listening on port 3000 | [Exhibit 5](#ex5) |
| 4 | Open Juice Shop in the browser | 🔵 Module 1 | Product page loads at `localhost:3000` | [Exhibit 3](#ex3) |
| 5 | Set up the Automated Scan | 🟠 Module 2 | URL `http://localhost:3000`, Client Spider ON | [Exhibit 4](#ex4) |
| 6 | Run the scan | 🟠 Module 2 | "Attack complete", 3 alerts | [Exhibit 6](#ex6) |
| 7 | CSP Header Not Set | 🟣 Module 3 | Medium, CWE-693 | [Exhibit 7](#ex7) |
| 8 | Cross-Domain Misconfiguration | 🟣 Module 3 | Medium, CWE-264, `Access-Control-Allow-Origin: *` | [Exhibit 8](#ex8) |
| 9 | Modern Web Application | 🟣 Module 3 | Informational, not a vulnerability | [Exhibit 9](#ex9) |

---

## 🔵 Module 1 — Setup and Target

Exhibits 1, 2, 5 and 3.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex1"></a>
<a href="screenshots/01-zap-home.png"><img src="screenshots/01-zap-home.png" width="380" alt="Exhibit 1"></a>
<br><b>Exhibit 1 — ZAP home</b>
<br><sub>ZAP 2.17.1 welcome screen</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex2"></a>
<a href="screenshots/02-target-down-timeout.png"><img src="screenshots/02-target-down-timeout.png" width="380" alt="Exhibit 2"></a>
<br><b>Exhibit 2 — Target unreachable</b>
<br><sub>"Connect timed out" on testphp, so the target was changed</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex5"></a>
<a href="screenshots/05-juice-shop-npm-start.png"><img src="screenshots/05-juice-shop-npm-start.png" width="380" alt="Exhibit 5"></a>
<br><b>Exhibit 5 — Juice Shop startup</b>
<br><sub><code>npm start</code> log: Node v24.24.0, port 3000</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex3"></a>
<a href="screenshots/03-juice-shop-running.png"><img src="screenshots/03-juice-shop-running.png" width="380" alt="Exhibit 3"></a>
<br><b>Exhibit 3 — Juice Shop running</b>
<br><sub>Product page open at <code>localhost:3000</code></sub>
</td>
</tr>
</table>

---

## 🟠 Module 2 — Automated Scan

Exhibits 4 and 6.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex4"></a>
<a href="screenshots/04-automated-scan-url.png"><img src="screenshots/04-automated-scan-url.png" width="380" alt="Exhibit 4"></a>
<br><b>Exhibit 4 — Scan settings</b>
<br><sub>URL, Dev Standard policy, Client Spider, before Attack</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex6"></a>
<a href="screenshots/06-scan-complete-alerts.png"><img src="screenshots/06-scan-complete-alerts.png" width="380" alt="Exhibit 6"></a>
<br><b>Exhibit 6 — Scan complete</b>
<br><sub>"Attack complete" with 3 alerts in the Alerts tab</sub>
</td>
</tr>
</table>

---

## 🟣 Module 3 — Findings

Exhibits 7 to 9.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex7"></a>
<a href="screenshots/07-finding-csp-header-not-set.png"><img src="screenshots/07-finding-csp-header-not-set.png" width="380" alt="Exhibit 7"></a>
<br><b>Exhibit 7 — CSP Header Not Set</b>
<br><sub>Risk Medium, Confidence High, CWE-693</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex8"></a>
<a href="screenshots/08-finding-cross-domain-misconfiguration.png"><img src="screenshots/08-finding-cross-domain-misconfiguration.png" width="380" alt="Exhibit 8"></a>
<br><b>Exhibit 8 — Cross-Domain Misconfiguration</b>
<br><sub>Risk Medium, evidence <code>Access-Control-Allow-Origin: *</code></sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex9"></a>
<a href="screenshots/09-finding-modern-web-application.png"><img src="screenshots/09-finding-modern-web-application.png" width="380" alt="Exhibit 9"></a>
<br><b>Exhibit 9 — Modern Web Application</b>
<br><sub>Informational, a note about JavaScript-built pages</sub>
</td>
<td></td>
</tr>
</table>

---

## 🎯 Verification Checklist

| Check | Method | Module | Status |
|:---:|---|---|:---:|
| First target reachable | ZAP Automated Scan on `testphp.vulnweb.com` | Module 1 | ⚠️ Failed (documented, target changed) |
| Local target running | `npm start` log and browser | Module 1 | ✅ Confirmed |
| Scan finished | ZAP progress line | Module 2 | ✅ Confirmed |
| Alerts read and explained | Alerts tab details | Module 3 | ✅ Confirmed (3 alerts) |
| Fixes applied and re-scanned | n/a | Module 3 | ➖ Not done (fixes are recommendations only) |

> [!NOTE]
> The scan ran only against my own local copy of Juice Shop, an intentionally vulnerable practice app. No other site was scanned.

---

<div align="center">

[⬆️ Back to top](#top) &nbsp;·&nbsp; [📖 Full README](README.md)

🕷️ **[OWASP ZAP](https://www.zaproxy.org)** · 🧃 **[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)** · 🧭 **[MITRE ATT&CK](https://attack.mitre.org)**

</div>
