<!-- ==================== HEADER ==================== -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:050D1A,40:0B1628,75:0F3D4A,100:168F79&text=Dipendra%20Ghimire&fontColor=FFFFFF&fontSize=56&fontAlignY=34&desc=Application%20Security%20%C2%B7%20Security%20Operations%20%C2%B7%20Adversarial%20ML&descColor=9FE8D8&descSize=16&descAlignY=56&animation=fadeIn" alt="Dipendra Ghimire" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3600&pause=1400&color=55D6BE&center=true&vCenter=true&width=780&height=45&lines=Junior+Security+Analyst+%7C+SOC+%7C+AppSec+%7C+Penetration+Testing;I+break+web+apps+%E2%80%94+then+write+the+detections+and+the+fixes;CVSS+9.4+RCE+%C2%B7+Custom+Wazuh+rules+from+scratch;Open+to+junior+%26+internship+roles+in+cybersecurity" alt="Typing SVG" />

<br/><br/>

<a href="https://www.linkedin.com/in/dipendra-ghimire-62b25a345/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0A66C2" />
</a>
&nbsp;
<a href="mailto:dipendrajr999@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=D14836" />
</a>
&nbsp;
<a href="https://youtu.be/H8oQ6NfKkWQ">
  <img src="https://img.shields.io/badge/Pen%20Test%20Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=FF0000" />
</a>
&nbsp;
<img src="https://img.shields.io/badge/Kathmandu%2C%20Nepal-0B7285?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=0B7285" />

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=dipen-dra&style=for-the-badge&color=168F79&label=Profile%20Views" alt="Profile views" />

</div>

<br/>

---

<!-- ==================== ABOUT ==================== -->
### 👋 About

Computing graduate (**BSc Hons · Coventry University · 2026**) focused on the complete security lifecycle:

> **Find** vulnerabilities → **Detect** attacks → **Build** systems that resist them

I work across application security, security operations, and adversarial machine learning — a combination most junior candidates have not yet explored.

**Target roles:** Junior Security Analyst · SOC Analyst · Application Security · Penetration Testing Intern (Nepal / Remote)

<br/>

<!-- ==================== HIGHLIGHTS ==================== -->
<div align="center">

| **9.4 CVSS** | **Wazuh** | **+33.5 pts** | **OWASP** |
|:------------:|:---------:|:-------------:|:---------:|
| Critical file-upload<br>→ Remote Code Execution | Custom decoders + rules<br>with automated IP blocking | Spam recall regained<br>via adversarial training | Top 10 controls<br>verified with Burp Suite |

</div>

<br/>

---

<!-- ==================== PROJECTS ==================== -->
### 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🔴 CrowdShield — Web Application Pen Test
`PTES` `Burp Suite` `Nmap` `CVSS 4.0` `OWASP WSTG`

Full penetration test of a bug-bounty platform inside an isolated, VPN-gated university laboratory.

- **Critical (CVSS 9.4)** unrestricted file upload → **Remote Code Execution**
- **SSRF** leading to local file disclosure and database credentials
- **SQL Injection** bypassing the 2FA / OTP authentication flow
- XSS session hijack PoC, IDOR, path traversal
- Formal technical report with CVSS 4.0 scoring, CWE mapping, and remediation guidance

[▶ Watch Full Demo](https://youtu.be/H8oQ6NfKkWQ)

</td>
<td width="50%" valign="top">

#### 🔵 Wazuh SIEM — Detection & Automated Response
`Wazuh` `Linux` `Bash` `MITRE ATT&CK`

Multi-VM detection laboratory (Kali attacker + Ubuntu SIEM host) focused on real-time detection and response.

- SSH brute-force and web attacks (SQLi, stored XSS) successfully detected
- **Custom decoders and detection rules** for non-standard application logs
- Automated IP blocking via active response
- Verified with `wazuh-logtest` and live dashboard validation
- Complete MITRE ATT&CK mapping and architecture documentation

[📂 Explore Repository](https://github.com/dipen-dra/siem-homelab)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🟣 Adversarial Robustness — SMS Spam Detection
`Python` `scikit-learn` `TF-IDF` `Logistic Regression`

Built a production-style spam classifier and then systematically attacked it to measure real-world fragility.

- Character-level (leetspeak) and semantic (WordNet synonym) evasion attacks
- Spam recall improved from **48.9% → 82.4%** after adversarial training
- Generalised to an **unseen** attack type: **57.3% → 74.0%**
- Demonstrated that high clean-data accuracy does not equal robustness

[📂 Explore Repository](https://github.com/dipen-dra/Adversarial-Robustness-in-SMS-Spam-Detection)

</td>
<td width="50%" valign="top">

#### 🟢 Nepali Grocery — Secure E-Commerce Platform
`MERN` `JWT` `OWASP` `Burp Suite`

Full-stack grocery application designed and hardened against real-world attack techniques.

- Secure token architecture using **HttpOnly + SameSite** cookies
- Multi-layered XSS defence (server-side sanitization + DOMPurify)
- Server-side price recalculation to prevent client-side manipulation
- File upload hardening, HPP protection, rate limiting, email OTP, Helmet

[📂 Repository](https://github.com/dipen-dra/Nepali_Grocery) · [▶ Demo](https://youtu.be/nOIi2BhZ7GE)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🟢 Swasthya Connect — Secure Telehealth Platform
`MERN` `Socket.IO` `Agora` `JWT` `RBAC`

Multi-role healthcare platform supporting patients, doctors, pharmacies, and administrators.

- JWT-based route protection with fine-grained Role-Based Access Control
- NoSQL injection and XSS sanitization throughout the stack
- Payment flow review for eSewa & Khalti (HMAC-SHA256 + server-side validation)
- Real-time communication and telehealth integrations

[📂 Frontend](https://github.com/dipen-dra/Swathya_Connect) · [📂 Backend](https://github.com/dipen-dra/Swathya_Connect_Backend)

</td>
<td width="50%" valign="top">

#### 🟠 Thesis — AI Heatmap Analysis of Midfield Play
`Python` `Streamlit` `K-Means` `Expected Threat` `Pandas`

Final-year project (ST6001CEM) delivering an interactive analytics dashboard for an FC Barcelona midfielder (2024–25 La Liga).

- Spatial heatmaps, passing networks, and high-value progression analysis
- **K-Means** role clustering (#6 / #8 / #10) with low-sample warnings
- Transparent Expected Threat (xT) model + percentile benchmarking against elite midfielders
- Ethics-first design: no single overall score, documented limitations, and model card

[📂 Explore Thesis](https://github.com/dipen-dra/thesis_final)

</td>
</tr>
</table>

<sub>Additional work: [Pressing Intensity & Match Outcomes Analytics](https://github.com/dipen-dra/Football) — XGBoost + SHAP pipeline on StatsBomb open data.</sub>

<br/>

---

<!-- ==================== TOOLKIT ==================== -->
### 🧰 Technical Toolkit

<div align="center">

| Domain | Technologies |
|:-------|:-------------|
| **🔴 Offensive Security** | Burp Suite · Nmap · Kali Linux · PTES · OWASP WSTG · CVSS 4.0 · CWE |
| **🔵 Defensive / SOC** | Wazuh SIEM · Custom Decoders & Rules · Active Response · MITRE ATT&CK · Log Analysis |
| **🛡️ Application Security** | OWASP Top 10 · XSS · CSRF · SQLi / NoSQLi · SSRF · IDOR · HPP · JWT · OAuth 2.0 · RBAC |
| **📊 Data & Analytics** | Pandas · NumPy · scikit-learn · K-Means · XGBoost · SHAP · Streamlit · Matplotlib / Seaborn |
| **🤖 ML Security** | Adversarial Robustness Testing · Adversarial Training · Model Evasion Analysis |

<br/>

<img src="https://skillicons.dev/icons?i=python,js,bash,react,nodejs,express,mongodb,mysql,linux,git,github,postman&theme=dark&perline=12" alt="Core Technologies" />

</div>

<br/>

---

<!-- ==================== GITHUB ACTIVITY ==================== -->
### 📈 GitHub Activity

<div align="center">

<img height="168" src="https://github-readme-stats.vercel.app/api?username=dipen-dra&show_icons=true&hide_border=true&bg_color=050D1A&title_color=55D6BE&icon_color=55D6BE&text_color=C9D1D9&border_radius=12" alt="GitHub Stats" />
&nbsp;
<img height="168" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dipen-dra&layout=compact&hide_border=true&bg_color=050D1A&title_color=55D6BE&text_color=C9D1D9&border_radius=12" alt="Top Languages" />

<br/><br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=dipen-dra&theme=dark&hide_border=true&background=050D1A&ring=55D6BE&fire=55D6BE&currStreakLabel=55D6BE&sideLabels=C9D1D9&dates=8B949E&border_radius=12" alt="GitHub Streak" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=dipen-dra&bg_color=050D1A&color=55D6BE&line=168F79&point=9FE8D8&area=true&hide_border=true" width="100%" alt="Contribution Graph" />

</div>

<br/>

---

<!-- ==================== FOCUS ==================== -->
### 🎯 Current Focus

- Deepening practical **web application security assessment** skills  
- Building advanced **SIEM detection engineering** and investigation capability  
- Strengthening **Linux**, **Python**, and automation proficiency  
- Producing clear, reproducible, evidence-backed **security reports**

<br/>

---

<!-- ==================== EDUCATION ==================== -->
### 🎓 Education

**BSc (Hons) Computing**  
Softwarica College of IT and E-Commerce  
In collaboration with **Coventry University**, United Kingdom  

**Graduated:** March 2026

<br/>

---

<!-- ==================== FOOTER ==================== -->
<div align="center">

**Open to junior and internship opportunities in cybersecurity.**  
Let’s connect.

<br/>

<a href="https://www.linkedin.com/in/dipendra-ghimire-62b25a345/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
&nbsp;
<a href="mailto:dipendrajr999@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<br/><br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=130&color=0:050D1A,40:0B1628,75:0F3D4A,100:168F79&section=footer" alt="Footer" />

</div>
