<!-- HEADER -->
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0B1628,60:0F3D4A,100:168F79&text=Dipendra%20Ghimire&fontColor=FFFFFF&fontSize=52&fontAlignY=36&desc=Application%20Security%20%C2%B7%20Security%20Operations%20%C2%B7%20Adversarial%20ML&descColor=9FE8D8&descSize=17&descAlignY=57&animation=fadeIn" alt="Dipendra Ghimire" />

<a href="https://github.com/dipen-dra">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=1100&color=55D6BE&center=true&vCenter=true&width=720&height=40&lines=Junior+Security+Analyst+%7C+SOC+%7C+AppSec+%7C+Pen+Testing;I+break+web+apps%2C+then+write+the+detections+and+fixes;CVSS+9.4+RCE+found+%C2%B7+Wazuh+rules+written+from+scratch;Open+to+junior+and+internship+roles+in+security" alt="Typing intro" />
</a>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dipendra-ghimire-62b25a345/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dipendrajr999@gmail.com)
[![Demo](https://img.shields.io/badge/Pen%20Test-Demo%20Video-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/H8oQ6NfKkWQ)
![Location](https://img.shields.io/badge/Kathmandu-Nepal-0B7285?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

<br/>

<!-- ABOUT -->
## 👋 About me

I'm a Computing graduate (BSc Hons, Coventry University, 2026) focused on the **full security loop**:

> 🔴 **Find** vulnerabilities &nbsp;→&nbsp; 🔵 **Detect** attacks &nbsp;→&nbsp; 🟢 **Build** software that resists them

I also test machine learning models against adversarial attacks, a corner of security most junior candidates haven't touched.

**Looking for:** junior security analyst · SOC analyst · application security / penetration testing internship (Nepal or remote).

<br/>

<!-- HIGHLIGHTS -->
<div align="center">

<table>
  <tr>
    <td align="center" width="25%"><h3>9.4</h3><sub><b>CVSS</b> critical file upload → remote code execution</sub></td>
    <td align="center" width="25%"><h3>Wazuh</h3><sub>custom decoders + rules, <b>auto IP blocking</b></sub></td>
    <td align="center" width="25%"><h3>+33.5 pts</h3><sub>spam recall regained via <b>adversarial training</b></sub></td>
    <td align="center" width="25%"><h3>OWASP</h3><sub>Top 10 controls <b>verified with Burp Suite</b></sub></td>
  </tr>
</table>

</div>

<br/>

<!-- PROJECTS -->
## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🔴 CrowdShield Pen Test
`PTES` `Burp Suite` `Nmap` `CVSS 4.0`

Full penetration test of a bug-bounty platform in an isolated, VPN-gated environment (university security module).

- **Critical (CVSS 9.4)** file upload bypass → **RCE**
- **SSRF** exposing local files and DB credentials
- **SQLi** bypassing the 2FA/OTP flow
- XSS session-hijack PoC, IDOR, path traversal
- Formal report: CVSS 4.0, CWE, OWASP/WSTG mapping

[▶ Watch demo](https://youtu.be/H8oQ6NfKkWQ)

</td>
<td width="50%" valign="top">

### 🔵 Wazuh SIEM Home Lab
`Wazuh` `Linux` `Bash` `MITRE ATT&CK`

Kali attacker + Ubuntu victim/SIEM host. Detects **and automatically blocks** attacks.

- SSH brute force and web attacks (SQLi, stored XSS) detected
- **Custom decoders and rules** for a custom log format
- Verified with `wazuh-logtest` and live dashboard
- Fixed 2 active-response bugs for reliable blocking
- MITRE ATT&CK mapping and architecture docs

[📂 View repository](https://github.com/dipen-dra/siem-homelab)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🟣 Adversarial Robustness: SMS Spam
`Python` `scikit-learn` `TF-IDF`

Built a spam classifier, then attacked it to measure how fragile it is.

- Leetspeak and WordNet synonym evasion attacks
- Recall **48.9% → 82.4%** after adversarial training
- Generalised to an **unseen** attack: **57.3% → 74.0%**
- Lesson: good clean-data accuracy ≠ robustness

[📂 View repository](https://github.com/dipen-dra/Adversarial-Robustness-in-SMS-Spam-Detection)

</td>
<td width="50%" valign="top">

### 🟢 Nepali Grocery: Secure E-Commerce
`MERN` `JWT` `OWASP` `Burp Suite`

Hardened and verified against real attack techniques.

- Tokens moved to **HttpOnly cookies** + SameSite
- Layered XSS defence (server + DOMPurify)
- Server-side price recalculation vs. tampering
- Upload hardening, HPP protection, rate limiting, 2FA, Helmet

[📂 Repository](https://github.com/dipen-dra/Nepali_Grocery) · [▶ Demo](https://youtu.be/nOIi2BhZ7GE)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🟢 Swasthya Connect: Secure Telehealth
`MERN` `Socket.IO` `Agora` `RBAC`

Multi-role platform: patients, doctors, pharmacies, admins.

- JWT route guarding + role-based access control
- NoSQL injection and XSS sanitization
- Reviewed eSewa / Khalti payments (HMAC-SHA256, server-side validation)

[📂 Frontend](https://github.com/dipen-dra/Swathya_Connect) · [📂 Backend](https://github.com/dipen-dra/Swathya_Connect_Backend)

</td>
<td width="50%" valign="top">

### 🟠 Thesis: AI Heatmap Analysis of Midfield Play
`Python` `Streamlit` `K-Means` `xT` `Pandas`

Final-year project (ST6001CEM): an interactive dashboard analysing an FC Barcelona midfielder's spatial behaviour, 2024-25 La Liga.

- Heatmaps, passing network and high-value progressions per match
- **K-Means** role detection (#6 / #8 / #10) with low-sample warnings
- Transparent **Expected Threat (xT)** model + percentile benchmarking vs 15 elite midfielders
- Ethics-first design: no single "overall score", documented limits, model card
- *Match files are simulated; season benchmarks use public stats.*

[📂 View repository](https://github.com/dipen-dra/thesis_final)

</td>
</tr>
</table>

<sub>Also: [Pressing Intensity & Match Outcomes Analytics](https://github.com/dipen-dra/Football), an XGBoost + SHAP pipeline on StatsBomb open data.</sub>

<br/>

<!-- TOOLKIT -->
## 🧰 Toolkit

<div align="center">

| | |
|:--|:--|
| **🔴 Offensive** | Burp Suite · Nmap · Kali Linux · PTES · OWASP WSTG · CVSS 4.0 · CWE |
| **🔵 Defensive** | Wazuh SIEM · custom decoders/rules · active response · MITRE ATT&CK · log analysis |
| **🛡️ AppSec** | OWASP Top 10 · XSS · CSRF · SQLi/NoSQLi · SSRF · IDOR · HPP · JWT · OAuth 2.0 · RBAC |
| **📊 Data & Analytics** | Pandas · NumPy · scikit-learn · K-Means · XGBoost · SHAP · Streamlit · Matplotlib / Seaborn |
| **🤖 ML Security** | Adversarial robustness testing · adversarial training · model evasion analysis |

<br/>

<img src="https://skillicons.dev/icons?i=python,js,bash,react,nodejs,express,mongodb,mysql,linux,git,github,postman&theme=dark&perline=12" alt="Tech stack" />

</div>

<br/>

<!-- STATS -->
## 📈 GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=dipen-dra&show_icons=true&hide_border=true&bg_color=0B1628&title_color=55D6BE&icon_color=55D6BE&text_color=C9D1D9" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dipen-dra&layout=compact&hide_border=true&bg_color=0B1628&title_color=55D6BE&text_color=C9D1D9" alt="Top languages" />

</div>

<br/>

<!-- LEARNING -->
## 🎯 Currently focused on

- 🔍 Practical **web application security assessment**
- 📡 **SIEM monitoring** and detection engineering
- 🐧 Linux and Python proficiency
- 📝 Clear, evidence-backed **security reporting**

<br/>

<!-- EDUCATION -->
## 🎓 Education

**BSc (Hons) Computing**: Softwarica College of IT and E-Commerce, in collaboration with Coventry University, UK · *Graduated March 2026*

<br/>

<!-- FOOTER -->
<div align="center">

**Open to junior and internship roles in security.** Let's talk.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dipendra-ghimire-62b25a345/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dipendrajr999@gmail.com)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:0B1628,60:0F3D4A,100:168F79&section=footer" alt="" />

</div>
