<div align="center">

# 🕷️ Burp Suite — OWASP Top 10 Testing

**Project 01 — Offensive Security**

Manual Web Exploitation · Burp Suite Proxy · PortSwigger Web Security Academy

![Burp Suite](https://img.shields.io/badge/Burp_Suite-Community_v2026.12.4-FF6633?style=for-the-badge&logo= &logoColor=white)
![PortSwigger](https://img.shields.io/badge/PortSwigger-Web_Security_Academy-0D1B2A?style=for-the-badge)
![OWASP](https://img.shields.io/badge/OWASP-Top_10-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

Four OWASP Top 10 vulnerability classes exploited end-to-end — intercepted, analyzed and solved using Burp Suite Community against PortSwigger's own vulnerable labs. Every request that triggered a bug is captured in Burp's proxy history as proof, not just the final "solved" banner.

</div>

---

## 📑 Table of Contents

1. [At a Glance](#at-a-glance)
2. [Project Background](#project-background)
3. [Environment](#environment)
4. [Project Flow](#project-flow)
5. [Module 1 — SQL Injection](#module-1)
6. [Module 2 — Cross-Site Scripting](#module-2)
7. [Module 3 — Access Control / IDOR](#module-3)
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

| 🎯 Vulnerability Classes | 🧪 Labs Solved | 🖼️ Screenshots | 💰 Cost |
|:---:|:---:|:---:|:---:|
| **4** | **4 / 4** | **21** | **$0** |

---

<a id="project-background"></a>
## 📖 Project Background

The goal of this project was to practice manual web application testing against real OWASP Top 10 vulnerability classes, using Burp Suite as the interception proxy and PortSwigger's Web Security Academy as the vulnerable target environment. Every lab was deliberately vulnerable by design (PortSwigger's own training infrastructure), so testing was legal and scoped to that platform only — no scanning or payload testing was done against any other site in this project.

One topic was selected per vulnerability class rather than attempting every available lab, to keep the project realistic to complete in one sitting while still covering each class end-to-end: identify the flaw, exploit it, and prove the exploit with evidence from Burp's own proxy history.

> [!NOTE]
> All four labs are Apprentice-level, chosen deliberately as the entry point into each vulnerability class. Deeper labs (Practitioner/Expert) in each category are a natural next step, not attempted here.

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
    title Project Flow — Four Vulnerability Classes
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Setup
    Burp Suite install and proxy configuration   :done, 2026-01-01, 1d
    section Testing
    Module 1 - SQL Injection                     :done, 2026-01-01, 1d
    Module 2 - Cross-Site Scripting               :done, 2026-01-01, 1d
    Module 3 - Access Control / IDOR              :done, 2026-01-01, 1d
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
  <img src="screenshots/06-sqli-lab-start.png" alt="Exhibit - SQLi lab start" width="850"><br>
  <em>Lab opened, not yet solved</em>
</p>

### Step 2 — Submit the injection payload ✅

Entered the payload below in the login form:

```
Username: administrator'--
Password: test
```

The trailing `'--` closes the SQL string early and comments out the rest of the query, including the password check — so any password value is accepted.

<p align="center">
  <img src="screenshots/07-sqli-payload-entered.png" alt="Exhibit - payload entered" width="850"><br>
  <em>Payload entered in the login form, before submission</em>
</p>

### Step 3 — Confirm the bypass ✅

Login succeeded as `administrator` with no valid password ever supplied.

<p align="center">
  <img src="screenshots/08-sqli-login-result.png" alt="Exhibit - lab solved" width="850"><br>
  <em>Logged in as administrator — lab marked Solved</em>
</p>

### Step 4 — Proof from Burp's proxy history ✅

Pulled the exact `POST /login` request from Burp's HTTP history to confirm the payload was sent and processed as expected, and that the server responded with a redirect and a new session cookie.

<p align="center">
  <img src="screenshots/09-sqli-burp-history.png" alt="Exhibit - Burp history proof" width="850"><br>
  <em>Burp Proxy &gt; HTTP history: request body shows the injected username; response shows a 302 redirect to the admin account</em>
</p>

---

<a id="module-2"></a>
## 🟠 Module 2 — Cross-Site Scripting (XSS)

**Lab:** Reflected XSS into HTML context with nothing encoded (Apprentice)
**Objective:** Get arbitrary JavaScript to execute in the browser by injecting it into a search parameter that is reflected back into the page unescaped.

### Step 1 — Access the lab ✅

<p align="center">
  <img src="screenshots/11-xss-lab-start.png" alt="Exhibit - XSS lab start" width="850"><br>
  <em>Lab opened, not yet solved</em>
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
  <img src="screenshots/12-xss-payload-result.png" alt="Exhibit - XSS alert fired" width="850"><br>
  <em>Alert box triggered via the injected script; URL shows the unencoded payload in the search parameter</em>
</p>

### Step 4 — Lab solved ✅

<p align="center">
  <img src="screenshots/13-xss-lab-solved.png" alt="Exhibit - XSS lab solved" width="850"><br>
  <em>Lab marked Solved after the alert fired</em>
</p>

---

<a id="module-3"></a>
## 🟡 Module 3 — Access Control / IDOR

**Lab:** Unprotected admin functionality (Apprentice)
**Objective:** Reach an admin panel with no authentication, by finding its hidden path and exploiting the fact that the server never checks who is allowed to access it.

### Step 1 — Discover the hidden path via robots.txt ✅

A direct guess at `/admin` returned nothing. The actual admin path was disclosed in the site's own `robots.txt` file, under the `Disallow` directive — a common real-world mistake where developers assume hiding a path from search engines is the same as securing it.

<p align="center">
  <img src="screenshots/15-idor-robots-txt.png" alt="Exhibit - robots.txt disclosure" width="850"><br>
  <em>robots.txt discloses the true admin path: <code>/administrator-panel</code></em>
</p>

### Step 2 — Access the admin panel directly ✅

Navigated straight to `/administrator-panel` with no login at any point. The panel loaded with full user management functionality exposed.

<p align="center">
  <img src="screenshots/16-idor-admin-panel.png" alt="Exhibit - admin panel access" width="850"><br>
  <em>Admin panel reached directly, no authentication performed — user list fully visible with delete actions</em>
</p>

### Step 3 — Exploit the exposed functionality ✅

Deleted the target user `carlos` using the panel's own "Delete" action, confirming the functionality is fully usable by an unauthenticated visitor.

<p align="center">
  <img src="screenshots/17-idor-lab-solved.png" alt="Exhibit - IDOR lab solved" width="850"><br>
  <em>User deleted successfully; lab marked Solved</em>
</p>

---

<a id="module-4"></a>
## 🟢 Module 4 — Authentication (2FA Bypass)

**Lab:** 2FA simple bypass (Apprentice)
**Objective:** Access a victim account's protected page without ever supplying a valid two-factor authentication code.

### Step 1 — Observe the flow on a known account ✅

Logged in with known credentials (`wiener:peter`) to observe the normal flow: after password submission, the app redirects to a `/login2` page asking for a 4-digit code.

<p align="center">
  <img src="screenshots/19-auth-2fa-page.png" alt="Exhibit - 2FA code page" width="850"><br>
  <em>App requests a 4-digit security code after password login</em>
</p>

### Step 2 — Repeat the flow for the victim account ✅

Logged in as the victim, `carlos`, using their known credentials. The app again presented the `/login2` code page, without yet granting access.

<p align="center">
  <img src="screenshots/20-auth-carlos-2fa-page.png" alt="Exhibit - victim 2FA page" width="850"><br>
  <em>Logged in as carlos; still sitting on the unsolved 2FA code page</em>
</p>

### Step 3 — Bypass the 2FA check ✅

Rather than submit a code, manually changed the URL from `/login2` directly to `/my-account`. The server never re-checked whether the 2FA step had actually been completed, so the account page loaded as `carlos` with no code ever supplied.

<p align="center">
  <img src="screenshots/21-auth-lab-solved.png" alt="Exhibit - auth lab solved" width="850"><br>
  <em>Victim's account page loaded directly — username "carlos" confirmed, lab marked Solved</em>
</p>

---

<a id="coverage-snapshot"></a>
## 🌟 Coverage Snapshot

| 🎯 Vulnerability Class | ✅ Status | 📌 Technique |
|---|---|---|
| SQL Injection | Solved | Comment-based injection (`'--`) to bypass login authentication |
| Cross-Site Scripting | Solved | Unencoded reflection of user input, executed as a `<script>` tag |
| Access Control / IDOR | Solved | Hidden path disclosed via `robots.txt`; no server-side authorization check |
| Authentication (2FA) | Solved | Direct navigation past the 2FA step; server trusted the client-side flow |

---

<a id="project-summary"></a>
## 📝 Project Summary

| Module | Root Cause | Key Outcome |
|---|---|---|
| SQL Injection | User input concatenated directly into a SQL query | Authenticated as administrator with no valid password |
| Cross-Site Scripting | User input reflected into HTML with no output encoding | Arbitrary JavaScript executed in the victim's browser context |
| Access Control / IDOR | Admin functionality had no server-side access check | Full user management panel reached and used with zero authentication |
| Authentication (2FA) | Second authentication factor not verified server-side before granting access | Victim account accessed without ever submitting a valid 2FA code |

---

<a id="challenges-fixes"></a>
## ⚠️ Challenges & Fixes

| ❌ Challenge | ✅ Fix |
|---|---|
| Initial admin panel guess (`/admin`) returned "Not Found" | Checked `robots.txt`, which disclosed the real path (`/administrator-panel`) |
| Wrong Burp proxy history entries reviewed at first (tracking/ad domains, unrelated login.portswigger.net SSO requests) | Filtered the HTTP history by the lab's own domain to isolate the correct `POST /login` request |
| First authentication lab picked ("2FA broken logic") was Practitioner-level and required Burp Intruder/brute-forcing, disproportionate to this project's scope | Switched to "2FA simple bypass" (Apprentice), which demonstrates the same class of flaw with a direct, reproducible exploit |
| A real account password was briefly typed into a test login field by mistake (login was not submitted, so it was not transmitted) | Caught before submission; flagged as a reminder to rotate that password as a precaution |

---

<a id="scope-limitations"></a>
## 🚧 Scope & Limitations

- **One lab per vulnerability class:** Each OWASP Top 10 category in this project has one solved Apprentice-level lab, not an exhaustive sweep of every available lab in that category.
- **Apprentice-level only:** Practitioner and Expert-level labs for these same categories (e.g. blind SQL injection, DOM-based XSS, 2FA brute-forcing with Burp Intruder macros) are a natural next step, not covered here.
- **Scoped entirely to PortSwigger's own training labs:** No payload, scan, or request in this project was ever sent to a target outside `web-security-academy.net`.
- **Burp Suite Community only:** No Burp Suite Professional features (automated scanner, advanced Intruder throughput) were used.

---

<a id="what-i-learned"></a>
## 🧠 What I Learned

- **Hiding a path is not the same as securing it.** The IDOR lab's admin panel was only "hidden" via `robots.txt`, which is public information, not an access control.
- **Client-side flow assumptions are a common root cause.** Both the IDOR and the 2FA bypass labs failed for the same underlying reason: the server trusted that a step had happened just because the client requested the next page in sequence.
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
| 14 | `14-idor-lab-start.png` | Access control lab opened, not solved |
| 15 | `15-idor-robots-txt.png` | `robots.txt` discloses the real admin path |
| 16 | `16-idor-admin-panel.png` | Admin panel reached with no authentication |
| 17 | `17-idor-lab-solved.png` | Target user deleted — lab solved |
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
    |-- 14-idor-lab-start.png
    |-- 15-idor-robots-txt.png
    |-- 16-idor-admin-panel.png
    |-- 17-idor-lab-solved.png
    |-- 18-auth-lab-start.png
    |-- 19-auth-2fa-page.png
    |-- 20-auth-carlos-2fa-page.png
    `-- 21-auth-lab-solved.png
```

<div align="center">

🕷️ **[Burp Suite](https://portswigger.net/burp)** · 🎓 **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** · 🛡️ **[OWASP Top 10](https://owasp.org/www-project-top-ten/)**

</div>
