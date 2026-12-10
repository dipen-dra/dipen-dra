```markdown
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0B1628,55:0F3D4A,100:168F79&text=DIPENDRA%20GHIMIRE&fontColor=FFFFFF&fontSize=46&fontAlignY=38&desc=APPLICATION%20SECURITY%20%7C%20SECURITY%20OPERATIONS%20%7C%20ML%20SECURITY&descColor=9FE8D8&descSize=14&descAlignY=60" width="100%" alt="Dipendra Ghimire - Cybersecurity" />
</p>

<h2 align="center">Junior Security Analyst</h2>

<p align="center">
  <strong>Application Security · SOC · Detection Engineering</strong>
</p>

<p align="center">
  Kathmandu, Nepal · BSc (Hons) Computing · Coventry University
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/dipendra-ghimire-62b25a345/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:dipendrajr999@gmail.com">Email</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/dipen-dra">GitHub</a>
</p>

---

## Profile

Computing graduate focused on practical cybersecurity across three connected areas:

- **Application Security:** identifying weaknesses and evaluating defensive controls.
- **Security Operations:** monitoring events, developing detections and investigating suspicious activity.
- **ML Security:** evaluating model robustness against adversarial inputs.

My projects combine security assessment, detection engineering and secure application development. I value reproducible testing, clear technical documentation and evidence-backed results.

**Career interests:** Junior Security Analyst · SOC Analyst · Application Security · Security Testing Intern

---

## Selected Results

<p align="center">
  <img src="https://img.shields.io/badge/CVSS%204.0-9.4-critical?style=flat-square" alt="CVSS 4.0 score 9.4" />
  <img src="https://img.shields.io/badge/Wazuh-Custom%20Detection%20Rules-168F79?style=flat-square" alt="Wazuh custom detection rules" />
  <img src="https://img.shields.io/badge/ML%20Recall-48.9%25%20%E2%86%92%2082.4%25-0B7285?style=flat-square" alt="Adversarial ML recall result" />
</p>

| Project | Result |
|---|---|
| CrowdShield | Reported critical file-upload vulnerability, scored CVSS 4.0 9.4 |
| Wazuh SIEM | Custom decoders, detection rules and automated response |
| SMS Spam Detection | 33.5 percentage-point recall improvement against character-based evasion |
| Secure Applications | Authentication, access control and application-security controls |

---

## Featured Projects

### 01 · CrowdShield — Web Application Penetration Test

**PTES · Burp Suite · Nmap · CVSS 4.0 · OWASP WSTG**

Security assessment of a bug-bounty web platform in an isolated, VPN-gated university lab environment.

**Assessment highlights**
- Identified a critical file-upload vulnerability, reported as CVSS 4.0 9.4, with remote code execution impact.
- Identified SSRF, SQL injection and authentication-flow weaknesses.
- Assessed XSS, IDOR, path traversal and business-logic vulnerabilities.
- Prepared a technical report with severity scoring, CWE references and remediation recommendations.

<p>
  <a href="https://youtu.be/H8oQ6NfKkWQ">
    <img src="https://img.shields.io/badge/Watch%20Project%20Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch CrowdShield demonstration" />
  </a>
</p>

---

### 02 · Wazuh SIEM — Detection & Automated Response

**Wazuh · Linux · Bash · MITRE ATT&CK**

A multi-VM security monitoring lab using Kali Linux and Ubuntu to explore attack detection and defensive response.

**What I worked on**
- Configured monitoring for SSH authentication activity.
- Developed custom Wazuh decoders and detection rules for application logs.
- Investigated simulated brute-force, SQL injection and stored-XSS events.
- Implemented automated IP-blocking responses.
- Troubleshot active-response issues and documented detection logic.
- Mapped detection scenarios to MITRE ATT&CK techniques.

<p>
  <a href="https://github.com/dipen-dra/siem-homelab">
    <img src="https://img.shields.io/badge/Explore%20Repository-181717?style=for-the-badge&logo=github" alt="Wazuh repository" />
  </a>
</p>

---

### 03 · Adversarial Robustness in SMS Spam Detection

**Python · Scikit-learn · TF-IDF · Logistic Regression**

An experiment investigating how adversarial text modifications affect machine-learning spam classification.

**What I worked on**
- Built a TF-IDF and Logistic Regression classification baseline.
- Evaluated leetspeak character substitution and WordNet synonym substitution.
- Applied adversarial training using character-obfuscated examples.
- Compared model performance on clean and adversarial inputs.

**Reported spam recall results**

| Evaluation | Baseline | Defended |
|---|---:|---:|
| Character substitution | 48.9% | 82.4% |
| Synonym substitution | 57.3% | 74.0% |

The synonym-based evaluation provides an additional test against an attack type not used during adversarial training.

<p>
  <a href="https://github.com/dipen-dra/Adversarial-Robustness-in-SMS-Spam-Detection">
    <img src="https://img.shields.io/badge/Explore%20Repository-181717?style=for-the-badge&logo=github" alt="Adversarial ML repository" />
  </a>
</p>

---

### 04 · Nepali Grocery — Secure E-Commerce

**MERN · JWT · OWASP · Burp Suite**

A full-stack grocery application with a focus on authentication, application security and payment-related functionality.

**Security work**
- Implemented token handling using HttpOnly cookies and SameSite settings.
- Applied layered XSS protections using backend sanitization and DOMPurify.
- Implemented server-side price recalculation.
- Worked on file-upload validation and HTTP parameter pollution protections.
- Included login rate limiting, email OTP and Helmet security headers.

<p>
  <a href="https://github.com/dipen-dra/Nepali_Grocery">
    <img src="https://img.shields.io/badge/Repository-181717?style=for-the-badge&logo=github" alt="Nepali Grocery repository" />
  </a>
  <a href="https://youtu.be/nOIi2BhZ7GE">
    <img src="https://img.shields.io/badge/Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Nepali Grocery demo" />
  </a>
</p>

---

### 05 · Swasthya Connect — Healthcare Platform

**MERN · Socket.IO · Agora · JWT · RBAC**

A multi-role healthcare platform for patients, doctors, pharmacies and administrators.

**Technical and security work**
- Worked across separate frontend and backend repositories.
- Implemented or explored JWT-based route protection and role-based access control.
- Worked with NoSQL injection and XSS protection measures.
- Reviewed eSewa and Khalti payment flows, including signature verification and server-side validation.
- Worked with real-time communication and telehealth integrations.

**Repositories:** [Frontend](https://github.com/dipen-dra/Swathya_Connect) · [Backend](https://github.com/dipen-dra/Swathya_Connect_Backend)

---

### 06 · Thesis — AI Heatmap Analysis of Midfield Play

**Python · Streamlit · K-Means · Expected Threat · Pandas**

Final-year project (ST6001CEM) analysing an FC Barcelona midfielder's spatial behaviour during the 2024–25 La Liga season.

**Project features**
- Spatial heatmaps, passing networks and progression analysis.
- K-Means-based role exploration across #6, #8 and #10 profiles.
- Expected Threat (xT) modelling and percentile benchmarking.
- Model limitations, low-sample warnings and documentation.

*Match files are simulated; season benchmarks use public statistics.*

<p>
  <a href="https://github.com/dipen-dra/thesis_final">
    <img src="https://img.shields.io/badge/Explore%20Thesis%20Repository-181717?style=for-the-badge&logo=github" alt="Thesis repository" />
  </a>
</p>

**Additional project:** [Pressing Intensity & Match Outcomes Analytics](https://github.com/dipen-dra/Football) — Python, XGBoost, SHAP and StatsBomb open data.

---

## Technical Toolkit

| Domain | Technologies |
|---|---|
| Application Security | Burp Suite, OWASP Top 10, OWASP WSTG, CVSS, CWE |
| Security Operations | Wazuh, custom decoders, detection rules, active response, MITRE ATT&CK |
| Security Concepts | XSS, CSRF, SQLi, NoSQL injection, SSRF, IDOR, HPP, JWT, RBAC |
| Programming | Python, JavaScript, PHP, Bash, SQL, R |
| Development | React, Node.js, Express, MongoDB, MySQL |
| Data & ML | Pandas, NumPy, Scikit-learn, K-Means, XGBoost, SHAP, Streamlit |
| Platforms & Tools | Linux, Kali Linux, Git, GitHub, Postman |

---

## Education

**BSc (Hons) Computing**

Softwarica College of IT and E-Commerce  
In collaboration with Coventry University, United Kingdom

Graduated: March 2026

---

## Current Focus

- Improving practical web application security assessment.
- Developing SIEM detection and investigation skills.
- Strengthening Linux, Python and scripting proficiency.
- Improving technical reporting and reproducible security testing.

---

## Contact

Interested in connecting with cybersecurity professionals and exploring suitable junior or internship opportunities.

<p align="center">
  <a href="https://www.linkedin.com/in/dipendra-ghimire-62b25a345/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:dipendrajr999@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact%20Me-168F79?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <sub>Thanks for visiting my profile.</sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:0B1628,55:0F3D4A,100:168F79&section=footer" width="100%" alt="Footer" />
</p>
```
