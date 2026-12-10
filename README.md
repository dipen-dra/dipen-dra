<div align="center">

# Dipendra Ghimire

**Junior Security Analyst · Application Security · SOC / Detection Engineering**

Kathmandu, Nepal · BSc (Hons) Computing, Coventry University (2026)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-dipendra--ghimire-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dipendra-ghimire-62b25a345/)
[![Email](https://img.shields.io/badge/Email-dipendrajr999%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:dipendrajr999@gmail.com)
![Open to](https://img.shields.io/badge/Open%20to-Junior%20%2F%20Intern%20Security%20Roles-0B7285?style=flat-square)

</div>

---

## About

I break web applications, then write the detections and fixes. My projects cover the full loop: **finding vulnerabilities** (penetration testing), **detecting attacks** (SIEM rules and automated response), and **building secure software** (authentication, access control, input handling).

I also test machine learning models against adversarial attacks, a side of security that most junior candidates haven't touched.

I'm looking for a **junior security analyst, SOC analyst, or application security / penetration testing internship** in Nepal or remote.

---

## Highlights

| | |
|---|---|
| 🎯 **CVSS 9.4** | Critical file upload flaw leading to remote code execution, found in a full pen test |
| 🛡️ **Wazuh SIEM** | Custom decoders and rules written from scratch, with automatic IP blocking |
| 🤖 **48.9% → 82.4%** | Spam recall recovered against an evasion attack through adversarial training |
| 🔐 **OWASP Top 10** | Controls implemented and verified with Burp Suite in two full-stack apps |

---

## Featured Projects

### 🔴 [CrowdShield Web Application Penetration Test](https://youtu.be/H8oQ6NfKkWQ)
`PTES` `Burp Suite` `Nmap` `CVSS 4.0` `OWASP WSTG`

Penetration test of a bug-bounty web platform in an isolated, VPN-gated environment, run as part of a university security module.

- Exploited a **critical (CVSS 9.4) arbitrary file upload** flaw by bypassing extension filtering, achieving remote code execution.
- Found **SSRF** in a payment-gateway integration exposing local files and database credentials, and an **SQL injection** that bypassed the 2FA/OTP flow.
- Chained stored and reflected XSS (session-hijacking PoC), path traversal, IDOR and business-logic flaws.
- Wrote a formal report with CVSS 4.0 scores, CWE references and remediation advice mapped to OWASP Top 10 and WSTG.

[▶ Watch the demo](https://youtu.be/H8oQ6NfKkWQ)

---

### 🔵 [Home Lab SIEM: Detection and Automated Response](https://github.com/dipen-dra/siem-homelab)
`Wazuh` `Linux` `Bash` `MITRE ATT&CK`

A Wazuh lab with a Kali attacker VM and an Ubuntu victim/SIEM host.

- Detects and **automatically blocks** SSH brute force and attacks (SQL injection, stored XSS) on a self-built vulnerable web app.
- Wrote **custom Wazuh decoders and rules** for a custom log format, verified with `wazuh-logtest` and the live dashboard.
- Fixed two faults in the active response pipeline (a binding collision and a stale-state bug) for reliable IP blocking.
- Documented the lab with architecture diagrams and MITRE ATT&CK mapping for each detection.

[📂 View repository](https://github.com/dipen-dra/siem-homelab)

---

### 🟣 [Adversarial Robustness in SMS Spam Detection](https://github.com/dipen-dra/Adversarial-Robustness-in-SMS-Spam-Detection)
`Python` `scikit-learn` `TF-IDF` `Logistic Regression`

Built a spam classifier, then attacked it to measure how fragile it really is.

- Two evasion attacks: **leetspeak character substitution** and **WordNet synonym substitution**, aimed at the model's top trigger words.
- **Adversarial training** raised spam recall from **48.9% to 82.4%** against the character attack, and from **57.3% to 74.0%** against a synonym attack it never saw in training.
- Takeaway: a model that scores well on clean data can't be assumed robust.

[📂 View repository](https://github.com/dipen-dra/Adversarial-Robustness-in-SMS-Spam-Detection)

---

### 🟢 Secure Full-Stack Applications
`MERN` `JWT` `RBAC` `OWASP`

| Project | Security work |
|---|---|
| **[Nepali Grocery Store](https://github.com/dipen-dra/Nepali_Grocery)** · [demo](https://youtu.be/nOIi2BhZ7GE) | Moved tokens from localStorage to **HttpOnly cookies** with SameSite (closing an XSS session-hijack vector); layered XSS protection (backend sanitization + DOMPurify); server-side price recalculation; upload hardening against null-byte and double-extension attacks; HPP protection; login rate limiting; email OTP 2FA; Helmet headers. Verified with Burp Suite. |
| **Swasthya Connect** · [frontend](https://github.com/dipen-dra/Swathya_Connect) · [backend](https://github.com/dipen-dra/Swathya_Connect_Backend) | Multi-role telehealth platform (patients, doctors, pharmacies, admins) with JWT route guarding and RBAC; NoSQL injection and XSS sanitization; reviewed eSewa and Khalti payment flows (HMAC-SHA256 signature checks, server-side validation); checked Socket.IO and Agora sessions for safe token handling. |

---

### 📊 [Pressing Intensity & Match Outcomes Analytics](https://github.com/dipen-dra/Football)
`Python` `Streamlit` `XGBoost` `SHAP`

Data pipeline and dashboard on StatsBomb football event data, with models predicting pressure success and match outcomes, explained with SHAP.

---

## Technical Toolkit

| Area | Tools and concepts |
|---|---|
| **Penetration Testing** | Burp Suite, Nmap, Kali Linux, PTES, OWASP WSTG, CVSS 4.0, CWE, security reporting |
| **Detection & Response** | Wazuh SIEM, custom decoders and rules, active response, MITRE ATT&CK, log analysis |
| **Application Security** | OWASP Top 10, XSS, CSRF, SQL/NoSQL injection, SSRF, IDOR, HPP, JWT, OAuth 2.0, RBAC |
| **ML Security** | Adversarial robustness testing, adversarial training, model evasion analysis |
| **Languages** | Python, JavaScript, Bash, SQL, PHP, R |
| **Frameworks & Data** | React, Node.js, Express, MongoDB, MySQL, PySpark, Pandas, scikit-learn |
| **Tools** | Linux, Git, GitHub, Postman |

<p>
<img src="https://skillicons.dev/icons?i=python,js,bash,react,nodejs,express,mongodb,mysql,linux,git,github&theme=dark" alt="skills" />
</p>

---

## Education

**BSc (Hons) Computing**, Softwarica College of IT and E-Commerce, in collaboration with Coventry University, UK · Graduated March 2026

---

## Currently Working On

- Improving practical web application security assessment
- Developing SIEM monitoring and detection engineering skills
- Strengthening Linux and Python proficiency
- Improving security documentation and technical reporting

---

<div align="center">

### Let's connect

I'm open to junior and internship roles in security. The best way to reach me is email or LinkedIn.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dipendra-ghimire-62b25a345/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dipendrajr999@gmail.com)

</div>
