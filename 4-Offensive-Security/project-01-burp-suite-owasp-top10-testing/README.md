<div align="center">

# 🕷️ Burp Suite — OWASP Top 10 Testing

**Project 01 — Offensive Security**

Manual Web Exploitation · Burp Suite Proxy · PortSwigger Web Security Academy

![Burp Suite](https://img.shields.io/badge/Burp_Suite-Community_v2026.12.4-FF6633?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/PortSwigger-Web_Security_Academy-0D1B2A?style=for-the-badge)
![OWASP](https://img.shields.io/badge/OWASP-Top_10-000000?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

Four vulnerability types from the OWASP Top 10, exploited end-to-end — intercepted, analyzed and solved using Burp Suite Community against PortSwigger's own vulnerable labs. Every request that triggered a bug is captured in Burp's proxy history as proof, not just the final "solved" banner.

### [📑 Open the visual index](BURP-INDEX.md)

</div>

---

## 📑 Table of Contents

1. [At a Glance](#at-a-glance)
2. [Project Background](#project-background)
3. [Environment](#environment)
4. [Project Flow](#project-flow)
5. [Module 1 — SQL Injection](#module-1)
6. [Module 2 — Cross-Site Scripting](#module-2)
7. [Module 3 — Broken Access Control](#module-3)
8. [Module 4 — Authentication](#module-4)
9. [Coverage Snapshot](#coverage-snapshot)
10. [Project Summary](#project-summary)
11. [Challenges & Fixes](#challenges-fixes)
12. [Scope & Limitations](#scope-limitations)
13. [What I Learned](#what-i-learned)
14. [Skills Demonstrated](#skills-demonstrated)
15. [Screenshot Index](#screenshot-index)
16. [Repo Structure](#repo-structure)

---

<a id="at-a-glance"></a>
## 📊 At a Glance

| 🎯 Vulnerability Types | 🧪 Labs Solved | 🖼️ Screenshots | 💰 Cost |
|:---:|:---:|:---:|:---:|
| **4** | **4 / 4** | **21** | **$0** |

---

<a id="project-background"></a>
## 📖 Project Background

The goal of this project was to practice manual web application testing against real vulnerability types from the OWASP Top 10, using Burp Suite as the interception proxy and PortSwigger's Web Security Academy as the vulnerable target environment. Every lab was deliberately vulnerable by design (PortSwigger's own training infrastructure), so testing was legal and scoped to that platform only — no scanning or payload testing was done against any other site in this project.

One topic was selected per vulnerability type rather than attempting every available lab, to keep the project realistic to complete in one sitting while still covering each type end-to-end: identify the flaw, exploit it, and prove the exploit with evidence from Burp's own proxy history.

> [!NOTE]
> All four labs are Apprentice-level, chosen deliberately as the entry point into each vulnerability type. Deeper labs (Practitioner/Expert) in each category are a natural next step, not attempted here.

---

<a id="environment"></a>
## 🖧 Environment

| Item | Value |
|---|---|
| **Proxy Tool** | Burp Suite Community Edition v2026.12.4 |
| **Browser** | Burp's built-in Chromium browser (pre-configured to route through the proxy) |
| **Target Platform** | PortSwigger Web Security Academy (portswigger.net/web-security) |
| **Target Scope** | Four Apprentice-level labs only — no scanning outside these labs |
| **Account** | Free PortSwigger account (no Burp Suite Professional license used) |

### 🗺️ Testing Path

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    BP["🕷️ Burp Suite<br/>Proxy + Browser"]:::tool --> PS["🎓 PortSwigger<br/>Web Security Academy"]:::target
    PS --> M1["🔴 SQLi"]:::m
    PS --> M2["🟠 XSS"]:::m
    PS --> M3["🟡 Access"]:::m
    PS --> M4["🟢 Auth"]:::m
    M1 & M2 & M3 & M4 --> HIST["📜 Burp Proxy history<br/>raw request/response proof"]:::proof
    classDef tool fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef target fill:#B9770E,stroke:#6E4409,stroke-width:2px,color:#FFFFFF
    classDef m fill:#76448A,stroke:#432752,stroke-width:2px,color:#FFFFFF
    classDef proof fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>All traffic for all four modules passed through the same Burp proxy session, so every exploit has a matching entry in Burp's HTTP history.</em></p>

---

<a id="project-flow"></a>
## ⏱️ Project Flow

```mermaid
%%{init: { 'theme': 'base', 'themeVariables': {
  'doneTaskBkgColor':'#117864', 'doneTaskBorderColor':'#083D33',
  'sectionBkgColor':'#D6DBDF', 'altSectionBkgColor':'#EAECEE',
  'taskTextColor':'#FFFFFF', 'taskTextOutsideColor':'#1B2631',
  'taskTextLightColor':'#FFFFFF',
  'titleColor':'#1B2A4A', 'fontSize':'18px'
}}}%%
gantt
    title Project Flow — Four Vulnerability Types
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Setup
    Burp Suite install and proxy configuration   :done, 2026-01-01, 1d
    section Testing
    Module 1 - SQL Injection                     :done, 2026-01-01, 1d
    Module 2 - Cross-Site Scripting               :done, 2026-01-01, 1d
    Module 3 - Broken Access Control               :done, 2026-01-01, 1d
    Module 4 - Authentication                     :done, 2026-01-01, 1d
```
<p align="center"><em>Dates are relative sequence markers, not calendar dates. All four modules complete.</em></p>

---

<a id="module-1"></a>
## 🔴 Module 1 — SQL Injection

**Lab:** SQL injection vulnerability allowing login bypass (Apprentice)
**Objective:** Bypass the login form using a SQL injection payload in the username field, without knowing any valid password.

### Step 1 — Access the lab ✅

Opened the lab in Burp's browser so all traffic would route through Burp's proxy.

<p align="center">
  <img src="screenshots/06-sqli-lab-start.png" alt="Exhibit 6 - SQLi lab start" width="850"><br>
  <em>Exhibit 6 — Lab opened, not yet solved</em>
</p>

### Step 2 — Submit the injection payload ✅

Entered the payload below in the login form:

```
Username: administrator'--
Password: test
```

The trailing `'--` closes the SQL string early and comments out the rest of the query, including the password check — so any password value is accepted.

<p align="center">
  <img src="screenshots/07-sqli-payload-entered.png" alt="Exhibit 7 - payload entered" width="850"><br>
  <em>Exhibit 7 — Payload entered in the login form, before submission</em>
</p>

### Step 3 — Confirm the bypass ✅

Login succeeded as `administrator` with no valid password ever supplied.

<p align="center">
  <img src="screenshots/08-sqli-login-result.png" alt="Exhibit 8 - lab solved" width="850"><br>
  <em>Exhibit 8 — Logged in as administrator — lab marked Solved</em>
</p>

### Step 4 — Proof from Burp's proxy history ✅

Pulled the exact `POST /login` request from Burp's HTTP history to confirm the payload was sent and processed as expected, and that the server responded with a redirect and a new session cookie.

<p align="center">
  <img src="screenshots/09-sqli-burp-history.png" alt="Exhibit 9 - Burp history proof" width="850"><br>
  <em>Exhibit 9 — Burp Proxy &gt; HTTP history: request body shows the injected username; response shows a 302 redirect to the admin account</em>
</p>

**Fix:** Use parameterized queries (prepared statements). Never build SQL by joining user input into the query.

---

<a id="module-2"></a>
## 🟠 Module 2 — Cross-Site Scripting (XSS)

**Lab:** Reflected XSS into HTML context with nothing encoded (Apprentice)
**Objective:** Get arbitrary JavaScript to execute in the browser by injecting it into a search parameter that is reflected back into the page unescaped.

### Step 1 — Access the lab ✅

<p align="center">
  <img src="screenshots/11-xss-lab-start.png" alt="Exhibit 11 - XSS lab start" width="850"><br>
  <em>Exhibit 11 — Lab opened, not yet solved</em>
</p>

### Step 2 — Inject the payload ✅

Entered the following payload into the blog's search box:

```html
<script>alert(1)</script>
```

Because the search term is reflected into the HTML response with no encoding, the browser executes it as a real script tag rather than displaying it as text.

### Step 3 — Confirm execution ✅

The payload executed, producing a native JavaScript alert box — proof that arbitrary script execution was achieved via user input.

<p align="center">
  <img src="screenshots/12-xss-payload-result.png" alt="Exhibit 12 - XSS alert fired" width="850"><br>
  <em>Exhibit 12 — Alert box triggered via the injected script; URL shows the unencoded payload in the search parameter</em>
</p>

### Step 4 — Lab solved ✅

<p align="center">
  <img src="screenshots/13-xss-lab-solved.png" alt="Exhibit 13 - XSS lab solved" width="850"><br>
  <em>Exhibit 13 — Lab marked Solved after the alert fired</em>
</p>

**Fix:** Encode output for the context it is placed in, and add a Content-Security-Policy header.

---

<a id="module-3"></a>
## 🟡 Module 3 — Broken Access Control

**Lab:** Unprotected admin functionality (Apprentice)
**Objective:** Reach an admin panel with no authentication, by finding its hidden path and exploiting the fact that the server never checks who is allowed to access it.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart TB
    A["🎯 Guess /admin"]:::start --> B{"Found?"}:::q
    B -->|no: Not Found| C["📄 Check /robots.txt"]:::seen
    C --> D{"Disallow line reveals a path?"}:::q
    D -->|yes: /administrator-panel| E["🔓 Admin panel reached<br/>no authentication"]:::ok
    B -->|yes| X["Access it directly"]:::unseen
    D -->|no| Y["Try another technique"]:::unseen
    classDef start fill:#2C3E70,stroke:#131B3A,stroke-width:2px,color:#FFFFFF
    classDef q fill:#B7950B,stroke:#6B5807,stroke-width:2px,color:#FFFFFF
    classDef seen fill:#B9770E,stroke:#6E4409,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    classDef unseen fill:#EAECEE,stroke:#707B7C,color:#3B4142,stroke-dasharray: 4 3
    linkStyle default stroke:#2C3E70,stroke-width:2px
```
<p align="center"><em>Green is the path that actually worked. Dashed boxes are branches that did not happen.</em></p>

### Step 1 — Discover the hidden path via robots.txt ✅

A direct guess at `/admin` returned nothing. The actual admin path was disclosed in the site's own `robots.txt` file, under the `Disallow` directive — a common real-world mistake where developers assume hiding a path from search engines is the same as securing it.

<p align="center">
  <img src="screenshots/15-access-control-robots-txt.png" alt="Exhibit 15 - robots.txt disclosure" width="850"><br>
  <em>Exhibit 15 — robots.txt discloses the true admin path: <code>/administrator-panel</code></em>
</p>

### Step 2 — Access the admin panel directly ✅

Navigated straight to `/administrator-panel` with no login at any point. The panel loaded with full user management functionality exposed.

<p align="center">
  <img src="screenshots/16-access-control-admin-panel.png" alt="Exhibit 16 - admin panel access" width="850"><br>
  <em>Exhibit 16 — Admin panel reached directly, no authentication performed — user list fully visible with delete actions</em>
</p>

### Step 3 — Exploit the exposed functionality ✅

Deleted the target user `carlos` using the panel's own "Delete" action, confirming the functionality is fully usable by an unauthenticated visitor.

<p align="center">
  <img src="screenshots/17-access-control-lab-solved.png" alt="Exhibit 17 - access control lab solved" width="850"><br>
  <em>Exhibit 17 — User deleted successfully; lab marked Solved</em>
</p>

**Fix:** Check on the server that the user is allowed to open every admin page. Hiding a path in robots.txt is not access control.

---

<a id="module-4"></a>
## 🟢 Module 4 — Authentication (2FA Bypass)

**Lab:** 2FA simple bypass (Apprentice)
**Objective:** Access a victim account's protected page without ever supplying a valid two-factor authentication code.

### Step 1 — Observe the flow on a known account ✅

Logged in with known credentials (`wiener:peter`) to observe the normal flow: after password submission, the app redirects to a `/login2` page asking for a 4-digit code.

<p align="center">
  <img src="screenshots/19-auth-2fa-page.png" alt="Exhibit 19 - 2FA code page" width="850"><br>
  <em>Exhibit 19 — App requests a 4-digit security code after password login</em>
</p>

### Step 2 — Repeat the flow for the victim account ✅

Logged in as the victim, `carlos`, using their known credentials. The app again presented the `/login2` code page, without yet granting access.

<p align="center">
  <img src="screenshots/20-auth-carlos-2fa-page.png" alt="Exhibit 20 - victim 2FA page" width="850"><br>
  <em>Exhibit 20 — Logged in as carlos; still sitting on the unsolved 2FA code page</em>
</p>

### Step 3 — Bypass the 2FA check ✅

Rather than submit a code, manually changed the URL from `/login2` directly to `/my-account`. The server never re-checked whether the 2FA step had actually been completed, so the account page loaded as `carlos` with no code ever supplied.

<p align="center">
  <img src="screenshots/21-auth-lab-solved.png" alt="Exhibit 21 - auth lab solved" width="850"><br>
  <em>Exhibit 21 — Victim's account page loaded directly — username "carlos" confirmed, lab marked Solved</em>
</p>

**Fix:** Store on the server that 2FA passed, and check it on every protected page.

> [!NOTE]
> Recommended fixes only, not applied or re-tested.

---

<a id="coverage-snapshot"></a>
## 🌟 Coverage Snapshot

| 🎯 Vulnerability Type | ✅ Status | 📌 Technique |
|---|---|---|
| SQL Injection | Solved | Comment-based injection (`'--`) to bypass login authentication |
| Cross-Site Scripting | Solved | Unencoded reflection of user input, executed as a `<script>` tag |
| Broken Access Control | Solved | Hidden path disclosed via `robots.txt`; no server-side authorization check |
| Authentication (2FA) | Solved | Direct navigation past the 2FA step; server trusted the client-side flow |

### 🧾 What the Evidence Proves

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px'}, 'flowchart': {'nodeSpacing': 24, 'rankSpacing': 34, 'padding': 8}}}%%
flowchart LR
    P["🕷️ Four solved labs"]:::c1 --> P1["✅ Proven<br/>each flaw exploited end-to-end"]:::ok
    P --> P2["✅ Proven<br/>raw request/response captured in Burp"]:::ok
    P --> N1["❌ Not proven<br/>the app is safe elsewhere"]:::bad
    P --> N2["❌ Not proven<br/>Practitioner/Expert variants of these bugs"]:::bad
    classDef c1 fill:#117864,stroke:#083D33,stroke-width:2px,color:#FFFFFF
    classDef ok fill:#1E8449,stroke:#0E4A28,stroke-width:2px,color:#FFFFFF
    classDef bad fill:#943126,stroke:#571C16,stroke-width:2px,color:#FFFFFF
    linkStyle default stroke:#2C3E70,stroke-width:2px
```

---

<a id="project-summary"></a>
## 📝 Project Summary

| Module | Root Cause | Key Outcome |
|---|---|---|
| SQL Injection | User input concatenated directly into a SQL query | Authenticated as administrator with no valid password |
| Cross-Site Scripting | User input reflected into HTML with no output encoding | Arbitrary JavaScript executed in the browser |
| Broken Access Control | Admin functionality had no server-side access check | Full user management panel reached and used with zero authentication |
| Authentication (2FA) | Second authentication factor not verified server-side before granting access | Victim account accessed without ever submitting a valid 2FA code |

---

<a id="challenges-fixes"></a>
## ⚠️ Challenges & Fixes

| ❌ Challenge | ✅ Fix |
|---|---|
| Initial admin panel guess (`/admin`) returned "Not Found" | Checked `robots.txt`, which disclosed the real path (`/administrator-panel`) |
| Wrong Burp proxy history entries reviewed at first (tracking/ad domains, unrelated login.portswigger.net SSO requests) | Filtered the HTTP history by the lab's own domain to isolate the correct `POST /login` request |
| First authentication lab picked ("2FA broken logic") was Practitioner-level and required Burp Intruder/brute-forcing, disproportionate to this project's scope | Switched to "2FA simple bypass" (Apprentice), which demonstrates the same class of flaw with a direct, reproducible exploit |

---

<a id="scope-limitations"></a>
## 🚧 Scope & Limitations

- **One lab per vulnerability type:** Each OWASP Top 10 category in this project has one solved Apprentice-level lab, not an exhaustive sweep of every available lab in that category.
- **Apprentice-level only:** Practitioner and Expert-level labs for these same categories (e.g. blind SQL injection, DOM-based XSS, 2FA brute-forcing with Burp Intruder macros) are a natural next step, not covered here.
- **Scoped entirely to PortSwigger's own training labs:** No payload, scan, or request in this project was ever sent to a target outside `web-security-academy.net`.
- **Burp Suite Community only:** No Burp Suite Professional features (automated scanner, advanced Intruder throughput) were used.
- **Fixes are recommendations only:** The fixes come from general security knowledge. I did not apply them or re-test.

---

<a id="what-i-learned"></a>
## 🧠 What I Learned

- **Hiding a path is not the same as securing it.** The broken access control lab's admin panel was only "hidden" via `robots.txt`, which is public information, not an access control.
- **Both labs failed because the server did not check for itself:** the admin page had no authorization check, and the account page never checked that 2FA had been completed.
- **Proxy history is the real evidence, not the "Solved" banner.** The banner shows the lab accepted the result; the request/response pair in Burp's history shows exactly what was sent and why it worked.

---

<a id="skills-demonstrated"></a>
## 🛠️ Skills Demonstrated

- Manual web application testing using Burp Suite as an interception proxy
- Identifying and exploiting SQL injection, reflected XSS, broken access control, and broken authentication logic
- Reading and interpreting raw HTTP requests/responses from Burp's Proxy history
- Reconnaissance via `robots.txt` to discover undocumented application paths
- Scoping manual testing strictly to an authorized target

---

<a id="screenshot-index"></a>
## 🖼️ Screenshot Index

| # | File | Shows |
|:---:|---|---|
| 1 | `01-portswigger-account.png` | PortSwigger account created and logged in |
| 2 | `02-burp-installed.png` | Burp Suite Community Edition v2026.12.4 installed |
| 3 | `03-burp-proxy-ready.png` | Burp's proxy and built-in browser ready (Intercept off) |
| 4 | `04-burp-browser-login.png` | Logged into PortSwigger via Burp's own browser |
| 5 | `05-sqli-lab-list.png` | SQL injection lab list, target lab identified |
| 6 | `06-sqli-lab-start.png` | SQLi lab opened, not solved |
| 7 | `07-sqli-payload-entered.png` | Login-bypass payload entered before submission |
| 8 | `08-sqli-login-result.png` | Logged in as administrator — lab solved |
| 9 | `09-sqli-burp-history.png` | Burp Proxy history: raw `POST /login` request/response proof |
| 10 | `10-xss-lab-list.png` | Cross-site scripting lab list, target lab identified |
| 11 | `11-xss-lab-start.png` | XSS lab opened, not solved |
| 12 | `12-xss-payload-result.png` | `<script>alert(1)</script>` executed successfully |
| 13 | `13-xss-lab-solved.png` | XSS lab marked Solved |
| 14 | `14-access-control-lab-start.png` | Access control lab opened, not solved |
| 15 | `15-access-control-robots-txt.png` | `robots.txt` discloses the real admin path |
| 16 | `16-access-control-admin-panel.png` | Admin panel reached with no authentication |
| 17 | `17-access-control-lab-solved.png` | Target user deleted — lab solved |
| 18 | `18-auth-lab-start.png` | Authentication (2FA) lab opened, not solved |
| 19 | `19-auth-2fa-page.png` | 2FA code page observed on a known account |
| 20 | `20-auth-carlos-2fa-page.png` | 2FA code page reached while logged in as the victim |
| 21 | `21-auth-lab-solved.png` | Victim's account page loaded directly — lab solved |

---

<a id="repo-structure"></a>
## 📁 Repo Structure

```text
project-01-burp-suite-owasp-top10-testing/
|-- README.md
|-- BURP-INDEX.md
`-- screenshots/
    |-- 01-portswigger-account.png
    |-- 02-burp-installed.png
    |-- 03-burp-proxy-ready.png
    |-- 04-burp-browser-login.png
    |-- 05-sqli-lab-list.png
    |-- 06-sqli-lab-start.png
    |-- 07-sqli-payload-entered.png
    |-- 08-sqli-login-result.png
    |-- 09-sqli-burp-history.png
    |-- 10-xss-lab-list.png
    |-- 11-xss-lab-start.png
    |-- 12-xss-payload-result.png
    |-- 13-xss-lab-solved.png
    |-- 14-access-control-lab-start.png
    |-- 15-access-control-robots-txt.png
    |-- 16-access-control-admin-panel.png
    |-- 17-access-control-lab-solved.png
    |-- 18-auth-lab-start.png
    |-- 19-auth-2fa-page.png
    |-- 20-auth-carlos-2fa-page.png
    `-- 21-auth-lab-solved.png
```

<div align="center">

🕷️ **[Burp Suite](https://portswigger.net/burp)** · 🎓 **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** · 🛡️ **[OWASP Top 10](https://owasp.org/www-project-top-ten/)**

</div>
