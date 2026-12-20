<a id="top"></a>
<div align="center">

# 🕷️ Project 01 — Index
### Burp Suite — OWASP Top 10 Testing
**Project 01 — Offensive Security Portfolio**

![Burp Suite](https://img.shields.io/badge/Burp_Suite-Community_v2026.12.4-FF6633?style=for-the-badge)
![PortSwigger](https://img.shields.io/badge/PortSwigger-Web_Security_Academy-0D1B2A?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-2EA043?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

**Quick guide to every step and screenshot in this project.**

### [📖 Open the full README](README.md)

</div>

---

<div align="center">

| 🧩 Modules | 🖼️ Screenshots | ✅ Labs Solved |
|:---:|:---:|:---:|
| **4** | **21** | **4 / 4** |

</div>

<p align="center">🧩 <b>Tool:</b> Burp Suite Community Edition v2026.12.4 · <b>Target:</b> PortSwigger Web Security Academy · <b>Browser:</b> Burp's built-in Chromium</p>

---

## 📑 Step Index

| # | Step | Module | Result | Evidence |
|:---:|---|:---:|---|:---:|
| 1 | Create PortSwigger account | 🔵 Setup | Logged in | [Exhibit 1](#ex1) |
| 2 | Install Burp Suite Community | 🔵 Setup | v2026.12.4 confirmed | [Exhibit 2](#ex2) |
| 3 | Open Burp's proxy and browser | 🔵 Setup | Intercept off, browser routed through Burp | [Exhibit 3](#ex3) |
| 4 | Log into PortSwigger via Burp's browser | 🔵 Setup | Session now visible in Burp's history | [Exhibit 4](#ex4) |
| 5 | Open SQL injection lab | 🔴 Module 1 | Lab loaded, not solved | [Exhibit 6](#ex6) |
| 6 | Submit login-bypass payload | 🔴 Module 1 | `administrator'--` / `test` entered | [Exhibit 7](#ex7) |
| 7 | Confirm bypass | 🔴 Module 1 | Logged in as administrator | [Exhibit 8](#ex8) |
| 8 | Verify via Burp history | 🔴 Module 1 | Raw `POST /login` request/response | [Exhibit 9](#ex9) |
| 9 | Open XSS lab | 🟠 Module 2 | Lab loaded, not solved | [Exhibit 11](#ex11) |
| 10 | Inject `<script>alert(1)</script>` | 🟠 Module 2 | Alert box fired | [Exhibit 12](#ex12) |
| 11 | Confirm lab solved | 🟠 Module 2 | Banner shows Solved | [Exhibit 13](#ex13) |
| 12 | Open access control lab | 🟡 Module 3 | Lab loaded, not solved | [Exhibit 14](#ex14) |
| 13 | Check `robots.txt` | 🟡 Module 3 | Admin path disclosed | [Exhibit 15](#ex15) |
| 14 | Reach admin panel directly | 🟡 Module 3 | No authentication required | [Exhibit 16](#ex16) |
| 15 | Delete target user | 🟡 Module 3 | Lab solved | [Exhibit 17](#ex17) |
| 16 | Open 2FA lab | 🟢 Module 4 | Lab loaded, not solved | [Exhibit 18](#ex18) |
| 17 | Observe 2FA flow (known account) | 🟢 Module 4 | `/login2` code page reached | [Exhibit 19](#ex19) |
| 18 | Repeat login as victim (carlos) | 🟢 Module 4 | `/login2` reached as carlos | [Exhibit 20](#ex20) |
| 19 | Bypass 2FA via direct URL | 🟢 Module 4 | Victim account accessed, lab solved | [Exhibit 21](#ex21) |

---

## 🔵 Setup — Account, Burp Install, Proxy

Exhibits 1 to 4.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex1"></a>
<a href="screenshots/01-portswigger-account.png"><img src="screenshots/01-portswigger-account.png" width="380" alt="Exhibit 1"></a>
<br><b>Exhibit 1 — PortSwigger account</b>
<br><sub>Account created and logged in (name/email redacted)</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex2"></a>
<a href="screenshots/02-burp-installed.png"><img src="screenshots/02-burp-installed.png" width="380" alt="Exhibit 2"></a>
<br><b>Exhibit 2 — Burp installed</b>
<br><sub>Community Edition v2026.12.4 startup screen</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex3"></a>
<a href="screenshots/03-burp-proxy-ready.png"><img src="screenshots/03-burp-proxy-ready.png" width="380" alt="Exhibit 3"></a>
<br><b>Exhibit 3 — Proxy ready</b>
<br><sub>Intercept off, Burp's browser launched</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex4"></a>
<a href="screenshots/04-burp-browser-login.png"><img src="screenshots/04-burp-browser-login.png" width="380" alt="Exhibit 4"></a>
<br><b>Exhibit 4 — Logged in via Burp</b>
<br><sub>PortSwigger session now routed through Burp (name/email redacted)</sub>
</td>
</tr>
</table>

---

## 🔴 Module 1 — SQL Injection

Exhibits 6 to 9.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex6"></a>
<a href="screenshots/06-sqli-lab-start.png"><img src="screenshots/06-sqli-lab-start.png" width="380" alt="Exhibit 6"></a>
<br><b>Exhibit 6 — Lab opened</b>
<br><sub>"SQL injection vulnerability allowing login bypass" — not solved</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex7"></a>
<a href="screenshots/07-sqli-payload-entered.png"><img src="screenshots/07-sqli-payload-entered.png" width="380" alt="Exhibit 7"></a>
<br><b>Exhibit 7 — Payload entered</b>
<br><sub><code>administrator'--</code> / <code>test</code>, before submission</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex8"></a>
<a href="screenshots/08-sqli-login-result.png"><img src="screenshots/08-sqli-login-result.png" width="380" alt="Exhibit 8"></a>
<br><b>Exhibit 8 — Bypass confirmed</b>
<br><sub>Logged in as administrator — lab solved</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex9"></a>
<a href="screenshots/09-sqli-burp-history.png"><img src="screenshots/09-sqli-burp-history.png" width="380" alt="Exhibit 9"></a>
<br><b>Exhibit 9 — Burp history proof</b>
<br><sub>Raw <code>POST /login</code> request/response</sub>
</td>
</tr>
</table>

---

## 🟠 Module 2 — Cross-Site Scripting

Exhibits 11 to 13.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex11"></a>
<a href="screenshots/11-xss-lab-start.png"><img src="screenshots/11-xss-lab-start.png" width="380" alt="Exhibit 11"></a>
<br><b>Exhibit 11 — Lab opened</b>
<br><sub>"Reflected XSS into HTML context with nothing encoded" — not solved</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex12"></a>
<a href="screenshots/12-xss-payload-result.png"><img src="screenshots/12-xss-payload-result.png" width="380" alt="Exhibit 12"></a>
<br><b>Exhibit 12 — Payload fired</b>
<br><sub><code>&lt;script&gt;alert(1)&lt;/script&gt;</code> executed</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex13"></a>
<a href="screenshots/13-xss-lab-solved.png"><img src="screenshots/13-xss-lab-solved.png" width="380" alt="Exhibit 13"></a>
<br><b>Exhibit 13 — Lab solved</b>
<br><sub>Banner confirms Solved</sub>
</td>
<td></td>
</tr>
</table>

---

## 🟡 Module 3 — Broken Access Control

Exhibits 14 to 17.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex14"></a>
<a href="screenshots/14-access-control-lab-start.png"><img src="screenshots/14-access-control-lab-start.png" width="380" alt="Exhibit 14"></a>
<br><b>Exhibit 14 — Lab opened</b>
<br><sub>"Unprotected admin functionality" — not solved</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex15"></a>
<a href="screenshots/15-access-control-robots-txt.png"><img src="screenshots/15-access-control-robots-txt.png" width="380" alt="Exhibit 15"></a>
<br><b>Exhibit 15 — robots.txt disclosure</b>
<br><sub>Admin path <code>/administrator-panel</code> leaked</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex16"></a>
<a href="screenshots/16-access-control-admin-panel.png"><img src="screenshots/16-access-control-admin-panel.png" width="380" alt="Exhibit 16"></a>
<br><b>Exhibit 16 — Admin panel reached</b>
<br><sub>No authentication performed</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex17"></a>
<a href="screenshots/17-access-control-lab-solved.png"><img src="screenshots/17-access-control-lab-solved.png" width="380" alt="Exhibit 17"></a>
<br><b>Exhibit 17 — Lab solved</b>
<br><sub>Target user deleted via the panel</sub>
</td>
</tr>
</table>

---

## 🟢 Module 4 — Authentication (2FA Bypass)

Exhibits 18 to 21.

<table>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex18"></a>
<a href="screenshots/18-auth-lab-start.png"><img src="screenshots/18-auth-lab-start.png" width="380" alt="Exhibit 18"></a>
<br><b>Exhibit 18 — Lab opened</b>
<br><sub>"2FA simple bypass" — not solved</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex19"></a>
<a href="screenshots/19-auth-2fa-page.png"><img src="screenshots/19-auth-2fa-page.png" width="380" alt="Exhibit 19"></a>
<br><b>Exhibit 19 — 2FA flow observed</b>
<br><sub><code>/login2</code> code page, known account</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="50%">
<a id="ex20"></a>
<a href="screenshots/20-auth-carlos-2fa-page.png"><img src="screenshots/20-auth-carlos-2fa-page.png" width="380" alt="Exhibit 20"></a>
<br><b>Exhibit 20 — Victim's 2FA page</b>
<br><sub>Logged in as carlos, code page reached</sub>
</td>
<td align="center" valign="top" width="50%">
<a id="ex21"></a>
<a href="screenshots/21-auth-lab-solved.png"><img src="screenshots/21-auth-lab-solved.png" width="380" alt="Exhibit 21"></a>
<br><b>Exhibit 21 — Bypass confirmed</b>
<br><sub>Victim account reached directly, lab solved</sub>
</td>
</tr>
</table>

---

## 🎯 Verification Checklist

| Check | Method | Module | Status |
|:---:|---|---|:---:|
| SQL injection bypass | Burp Proxy &gt; HTTP history, raw request/response | Module 1 | ✅ Confirmed |
| XSS payload executed | Alert box fired in-browser | Module 2 | ✅ Confirmed |
| Admin panel reached with no auth | Direct navigation, no login performed | Module 3 | ✅ Confirmed |
| 2FA step bypassed | Direct URL navigation past `/login2` | Module 4 | ✅ Confirmed |
| Scope respected | All requests scoped to `web-security-academy.net` only | All | ✅ Confirmed |

> [!NOTE]
> All four labs were solved against PortSwigger's own intentionally vulnerable training environment. No payload or scan in this project targeted any other site.

---

<div align="center">

[⬆️ Back to top](#top) &nbsp;·&nbsp; [📖 Full README](README.md)

🕷️ **[Burp Suite](https://portswigger.net/burp)** · 🎓 **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** · 🛡️ **[OWASP Top 10](https://owasp.org/www-project-top-ten/)**

</div>
