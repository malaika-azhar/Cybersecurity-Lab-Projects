<div align="center">

# 🕷️ OWASP ZAP Automated Scan — Juice Shop

**Project 02 — Offensive Security Portfolio**

Automated Vulnerability Scanning (OWASP ZAP)

![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-2.17.1-00549E?style=for-the-badge)
![Juice Shop](https://img.shields.io/badge/Target-OWASP_Juice_Shop-F9A825?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-24.24.0-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

One automated ZAP scan against a practice web app running on my own PC. ZAP reported three alerts: two Medium and one Informational. Each one is backed by a screenshot, the target change is explained, and every limit of the scan is written down.

### [📑 Open the visual index](ZAP-INDEX.md)

</div>

---

## 📑 Table of Contents

1. [At a Glance](#at-a-glance)
2. [Project Background](#project-background)
3. [Environment](#environment)
4. [Target Change](#target-change)
5. [Setup — Target and Scanner](#setup)
6. [Scan — Automated Scan on Juice Shop](#scan)
7. [Finding 1 — CSP Header Not Set](#finding-1)
8. [Finding 2 — Cross-Domain Misconfiguration](#finding-2)
9. [Finding 3 — Modern Web Application](#finding-3)
10. [Findings Summary](#findings-summary)
11. [Challenges & Fixes](#challenges-fixes)
12. [Scope & Limitations](#scope-limitations)
13. [What I Learned](#what-i-learned)
14. [Skills Demonstrated](#skills-demonstrated)
15. [Screenshot Index](#screenshot-index)
16. [Repo Structure](#repo-structure)

---

<a id="at-a-glance"></a>
## 📊 At a Glance

| 🧩 Scan Runs | 🚩 Alerts | 🟠 Medium | 🔵 Informational | 🖼️ Screenshots | 💰 Cost |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **1** | **3** | **2** | **1** | **9** | **$0** |

---

<a id="project-background"></a>
## 📖 Project Background

In Project 1 I tested a web app **by hand** with Burp Suite. In this project a tool does the work: OWASP ZAP crawls the app and checks it automatically. The goal is to run the scan, read the alerts, and explain what each one means and how to fix it.

- **Scan:** ZAP Automated Scan against `http://localhost:3000`.
- **Findings:** Three alerts, each opened in the Alerts tab and screenshotted.
- **Fixes:** One recommended fix per finding. These are recommendations only, I did not apply them or re-scan.

> [!NOTE]
> Juice Shop is an intentionally vulnerable practice app made by OWASP. Its issues are on purpose, so these results show how ZAP reports problems, not the risk of a real website. Items taken from my own notes, with no screenshot behind them, are marked 📝.

> [!IMPORTANT]
> The scan ran **only** against my own local copy of Juice Shop. No other website was scanned.

---

<a id="environment"></a>
## 🖧 Environment

| Item | Value |
|---|---|
| **Scanner** | OWASP ZAP 2.17.1, Standard Mode (Exhibit 1) |
| **Target** | OWASP Juice Shop 20.5.0, `http://localhost:3000` (Exhibits 3 and 5) |
| **Target runtime** | Node.js v24.24.0 on win32 x64, started with `npm start` (Exhibit 5) |
| **Java for ZAP** | Eclipse Temurin JDK 📝 |
| **Scan policy** | Dev Standard (Exhibit 4) |
| **Spiders** | Traditional spider ON. Modern spider: Client Spider with Firefox Headless, "If Modern" (Exhibit 4) |
| **Docker** | Not used. Juice Shop ran directly on Node.js |
| **Work Date** | Dec 20, 2026 |

### 🗺️ Scan Path

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    ZAP["🕷️ OWASP ZAP<br/>Automated Scan"]:::zap --> JS["🧃 Juice Shop<br/>localhost:3000"]:::target
    JS --> AL["🚩 Alerts tab<br/>3 alerts"]:::alerts
    classDef zap fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef target fill:#B9770E,stroke:#6E4409,stroke-width:2px,color:#FFFFFF
    classDef alerts fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>Both ZAP and Juice Shop ran on the same PC. The diagram shows the path, it is not a screenshot.</em></p>

---

<a id="target-change"></a>
## 🔀 Target Change

The first target was `http://testphp.vulnweb.com`, a public practice site. It could not be reached, so the target was changed.

<p align="center">
  <img src="screenshots/02-target-down-timeout.png" alt="Exhibit 2 - ZAP cannot reach testphp" width="850"><br>
  <em>Exhibit 2 — ZAP progress line: "Failed to attack the URL: Connect to http://testphp.vulnweb.com:80 failed: Connect timed out". Nothing was scanned</em>
</p>

| Check | Result |
|---|---|
| ZAP on `testphp.vulnweb.com` | Connect timed out (Exhibit 2) |
| Chrome on `testphp.vulnweb.com` | `ERR_CONNECTION_TIMED_OUT` 📝 |
| Public status checker | Reported the site as down 📝 |
| Backup site `demo.testfire.net` | `ERR_CONNECTION_REFUSED` 📝 |

Both public sites were down, so I ran Juice Shop on my own PC. It does not depend on the internet and cannot be taken down by someone else.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart TB
    A["🎯 testphp.vulnweb.com"]:::start --> B{"Reachable?"}:::q
    B -->|no: timed out| C["🎯 demo.testfire.net"]:::start
    C --> D{"Reachable?"}:::q
    D -->|no: refused| E["🧃 Juice Shop on localhost:3000"]:::seen
    B -->|yes| X["Scan it"]:::unseen
    D -->|yes| Y["Scan it"]:::unseen
    classDef start fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef q fill:#B7950B,stroke:#6B5807,stroke-width:2px,color:#FFFFFF
    classDef seen fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    classDef unseen fill:#EAECEE,stroke:#707B7C,color:#3B4142,stroke-dasharray: 4 3
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>Green is the target that was actually scanned. Dashed boxes are paths that did not happen.</em></p>

---

<a id="setup"></a>
## 🔵 Setup — Target and Scanner

**Objective:** Get the scanner and the target both running before any scan starts.

### Step 1 — ZAP is installed and open ✅

<p align="center">
  <img src="screenshots/01-zap-home.png" alt="Exhibit 1 - ZAP home screen" width="850"><br>
  <em>Exhibit 1 — ZAP 2.17.1 welcome screen with the Automated Scan, Manual Explore and Learn More buttons</em>
</p>

### Step 2 — Start Juice Shop locally ✅

```
npm start
```

<p align="center">
  <img src="screenshots/05-juice-shop-npm-start.png" alt="Exhibit 5 - Juice Shop startup log" width="850"><br>
  <em>Exhibit 5 — Startup log: Node.js v24.24.0 detected, OS win32, port 3000 available, "Server listening on port 3000". The WARNING lines are about optional challenges (Alchemy key, local LLM API) that the log says will not work as intended</em>
</p>

### Step 3 — Confirm the app opens in a browser ✅

<p align="center">
  <img src="screenshots/03-juice-shop-running.png" alt="Exhibit 3 - Juice Shop in the browser" width="850"><br>
  <em>Exhibit 3 — OWASP Juice Shop product page at <code>localhost:3000</code>. The browser profile icon is covered with a black box</em>
</p>

---

<a id="scan"></a>
## 🟢 Scan — Automated Scan on Juice Shop

**Objective:** Run ZAP's Automated Scan against the local target and collect the alerts.

### Step 4 — Enter the target and check the options ✅

<p align="center">
  <img src="screenshots/04-automated-scan-url.png" alt="Exhibit 4 - Automated Scan settings" width="850"><br>
  <em>Exhibit 4 — Automated Scan screen before pressing Attack: URL <code>http://localhost:3000</code>, policy Dev Standard, traditional spider ON, Client Spider with Firefox Headless. Progress: "Not started"</em>
</p>

The Client Spider is used because Juice Shop is a single-page app. Its pages are built by JavaScript, so a classic crawler alone would miss part of it.

### Step 5 — Press Attack and wait for the scan to finish ✅

<p align="center">
  <img src="screenshots/06-scan-complete-alerts.png" alt="Exhibit 6 - Scan complete with 3 alerts" width="850"><br>
  <em>Exhibit 6 — Progress: "Attack complete - see the Alerts tab for details of any issues found". Alerts (3): CSP Header Not Set (Systemic), Cross-Domain Misconfiguration (Systemic), Modern Web Application (4)</em>
</p>

🎯 **Result:** The scan finished and ZAP reported 3 alerts. The status bar counts 0 High, 2 Medium, 0 Low and 1 Informational.

---

<a id="finding-1"></a>
## 🟠 Finding 1 — Content Security Policy (CSP) Header Not Set

<p align="center">
  <img src="screenshots/07-finding-csp-header-not-set.png" alt="Exhibit 7 - CSP Header Not Set" width="850"><br>
  <em>Exhibit 7 — Alert details: Risk Medium, Confidence High, CWE-693, WASC-15, passive rule 10038</em>
</p>

| Field | Value |
|---|---|
| Alert | Content Security Policy (CSP) Header Not Set (Systemic) |
| URL | `http://localhost:3000` |
| Risk / Confidence | Medium / High |
| CWE / WASC | 693 / 15 |
| Source | Passive (10038 - Content Security Policy (CSP) Header Not Set) |

**What it is:** The server's responses do not send a `Content-Security-Policy` header. That header tells the browser which scripts and resources a page may load. Without it, an injected script (for example from an XSS bug) has fewer limits. The visible response headers in Exhibit 9 also show no CSP line, which fits this alert.

**Recommended fix** (not applied or re-tested here):
- Add a `Content-Security-Policy` response header, for example `Content-Security-Policy: default-src 'self'`.
- Test it with `Content-Security-Policy-Report-Only` first, so nothing breaks, then enforce it.
- In a Node/Express app, the `helmet` middleware can set this header.

---

<a id="finding-2"></a>
## 🟠 Finding 2 — Cross-Domain Misconfiguration

<p align="center">
  <img src="screenshots/08-finding-cross-domain-misconfiguration.png" alt="Exhibit 8 - Cross-Domain Misconfiguration" width="850"><br>
  <em>Exhibit 8 — Alert details: URL <code>/robots.txt</code>, Risk Medium, Confidence Medium, Evidence <code>Access-Control-Allow-Origin: *</code>, CWE-264, WASC-14, passive rule 10098</em>
</p>

| Field | Value |
|---|---|
| Alert | Cross-Domain Misconfiguration (Systemic) |
| URL | `http://localhost:3000/robots.txt` |
| Risk / Confidence | Medium / Medium |
| Evidence | `Access-Control-Allow-Origin: *` |
| CWE / WASC | 264 / 14 |
| Source | Passive (10098 - Cross-Domain Misconfiguration) |
| ZAP description (visible) | "Web browser data loading may be possible, due to a Cross Origin Resource Sharing (CORS) misconfiguration on the web server." |

**What it is:** The server answers with `Access-Control-Allow-Origin: *`, which lets pages from **any** website read its responses in a browser. The same header also appears in the response shown in Exhibit 9.

**Recommended fix** (not applied or re-tested here):
- Replace `*` with a short allowlist of origins that really need access.
- Do not send CORS headers on files that never need cross-origin access.
- Never allow `*` on endpoints that return private or logged-in data.

---

<a id="finding-3"></a>
## 🔵 Finding 3 — Modern Web Application

<p align="center">
  <img src="screenshots/09-finding-modern-web-application.png" alt="Exhibit 9 - Modern Web Application" width="850"><br>
  <em>Exhibit 9 — Alert details: Risk Informational, Confidence Medium. The evidence is a JavaScript block (<code>window.cookieconsent.initialise</code>). The Response tab above lists the response headers</em>
</p>

| Field | Value |
|---|---|
| Alert | Modern Web Application (4 instances) |
| URL | `http://localhost:3000` |
| Risk / Confidence | Informational / Medium |
| Evidence | A `<script>` block that starts the cookie-consent banner |

**What it is:** This is **not a vulnerability**. ZAP is telling me the app is built with JavaScript (a "modern" app), so a normal crawler may miss pages. That is why the Client Spider was switched on in Exhibit 4.

**Headers visible in Exhibit 9:** `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Permissions-Policy: payment=(self)`, `X-Recruiting: /#/jobs`. Only the first four are security-related, and no `Content-Security-Policy` line is visible among them.

**Fix:** None needed. When scanning apps like this, use a scan method that runs JavaScript.

---

<a id="findings-summary"></a>
## 📝 Findings Summary

| # | Alert | Risk | Where | Fix in one line |
|:---:|---|:---:|---|---|
| 1 | CSP Header Not Set | 🟠 Medium | `http://localhost:3000` | Send a `Content-Security-Policy` header |
| 2 | Cross-Domain Misconfiguration | 🟠 Medium | `/robots.txt` | Replace `Access-Control-Allow-Origin: *` with an origin allowlist |
| 3 | Modern Web Application | 🔵 Informational | `http://localhost:3000` | None, use a JavaScript-aware spider |

### 🧾 What the Evidence Proves

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    S["🕷️ One ZAP scan"]:::c1 --> P1["✅ Proven<br/>3 alerts reported"]:::ok
    S --> N1["❌ Not proven<br/>the app has no other bugs"]:::bad
    S --> N2["❌ Not proven<br/>the fixes work"]:::bad
    classDef c1 fill:#117864,stroke:#083D33,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    classDef bad fill:#943126,stroke:#571C16,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```

---

<a id="challenges-fixes"></a>
## ⚠️ Challenges & Fixes

| ❌ Challenge | ✅ Fix |
|---|---|
| The original target `testphp.vulnweb.com` timed out (Exhibit 2) | Moved to Juice Shop on my own PC |
| The backup site `demo.testfire.net` refused the connection 📝 | Same fix. A local target does not depend on other people's servers |
| The ZAP installer could not find Java 📝 | Installed Eclipse Temurin JDK, then ran the ZAP installer again |
| The latest Node.js LTS (v26) is newer than the versions Juice Shop lists as supported 📝 | Installed Node.js 24 and used the matching Juice Shop build (`node24_win32_x64`) |
| The URL box had a wrong address (`vulnhub` instead of `vulnweb`) and later `localhost: 3000` with a space 📝 | Caught both before pressing Attack (progress was still "Not started"), corrected them, then scanned |

<sub>📝 = taken from my notes, no screenshot in this repo shows it.</sub>

---

<a id="scope-limitations"></a>
## 🚧 Scope & Limitations

- **Practice target:** Juice Shop is built to be vulnerable. These alerts say little about real-world sites.
- **Only 3 alerts:** This run reported no SQL injection or XSS alerts, even though Juice Shop has such bugs by design. I did not investigate why, so the scan should not be read as "the app is safe".
- **One run, default settings:** Dev Standard policy, one scan. I did not tune the scan or compare runs.
- **Not recorded:** How long the scan took, how many URLs it found, and what the Active Scan tab did.
- **Fixes are untested:** The recommended fixes come from general security knowledge. I did not apply them or re-scan, so I cannot claim they remove the alerts.
- **Panels partly cut off:** The Description and Solution parts of the alerts are not fully visible in Exhibits 7 to 9. The fix text is my own wording, except the quoted ZAP description in Finding 2.
- **No exploitation:** Nothing was manually tested or exploited. These are scanner reports only.
- **Lab size:** One Windows PC, one target running on the same PC.

These gaps are marked in the project instead of being hidden, so the results show what was actually proven.

---

<a id="what-i-learned"></a>
## 🧠 What I Learned

- **Check that the target is reachable first.** A "Connect timed out" error means the scan never started, and it is not a finding.
- **A local target is more reliable.** It cannot go down because of someone else's server, and it is clearly legal to scan.
- **Single-page apps need a JavaScript-aware spider.** ZAP's own "Modern Web Application" alert points at this.
- **Passive alerts are header checks.** CSP and CORS alerts come from reading response headers, not from attacking the app.
- **An alert is a lead, not a verdict.** I still have to read the evidence, judge the risk and test the fix.
- **A screenshot must show the claim.** If a screenshot does not show a result, it does not go into the findings.
- **Manual vs automated:** Burp (Project 1) shows exactly what I send and receive. ZAP covers more ground faster, but reports more general issues.

---

<a id="skills-demonstrated"></a>
## 🛠️ Skills Demonstrated

- Installing and running OWASP ZAP and its Java requirement
- Running a web app locally with Node.js, without Docker
- Configuring an Automated Scan (policy, traditional spider, Client Spider)
- Reading ZAP alerts: risk, confidence, CWE, WASC, evidence and rule source
- Explaining findings and recommending fixes (CSP header, CORS allowlist)
- Handling an unreachable target and documenting the change
- Covering personal details in screenshots and separating proven results from notes and limits

---

<a id="screenshot-index"></a>
## 🖼️ Screenshot Index

| # | File | Shows |
|:---:|---|---|
| 1 | `01-zap-home.png` | ZAP 2.17.1 welcome screen |
| 2 | `02-target-down-timeout.png` | ZAP "Connect timed out" on testphp |
| 3 | `03-juice-shop-running.png` | Juice Shop open at `localhost:3000` |
| 4 | `04-automated-scan-url.png` | Automated Scan settings before Attack |
| 5 | `05-juice-shop-npm-start.png` | Juice Shop startup log |
| 6 | `06-scan-complete-alerts.png` | "Attack complete" and the 3 alerts |
| 7 | `07-finding-csp-header-not-set.png` | CSP Header Not Set details |
| 8 | `08-finding-cross-domain-misconfiguration.png` | Cross-Domain Misconfiguration details |
| 9 | `09-finding-modern-web-application.png` | Modern Web Application details |

---

<a id="repo-structure"></a>
## 📁 Repo Structure

```text
project-02-owasp-zap-automated-scan/
|-- README.md
|-- ZAP-INDEX.md
`-- screenshots/
    |-- 01-zap-home.png
    |-- 02-target-down-timeout.png
    |-- 03-juice-shop-running.png
    |-- 04-automated-scan-url.png
    |-- 05-juice-shop-npm-start.png
    |-- 06-scan-complete-alerts.png
    |-- 07-finding-csp-header-not-set.png
    |-- 08-finding-cross-domain-misconfiguration.png
    `-- 09-finding-modern-web-application.png
```

<div align="center">

🕷️ **[OWASP ZAP](https://www.zaproxy.org)** · 🧃 **[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)** · 📚 **[OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/)**

</div>
