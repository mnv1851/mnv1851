
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1020,50:1d4ed8,100:ef4444&height=190&section=header&text=Manav%20Sadyora&fontSize=52&fontColor=ffffff&animation=fadeIn&desc=Security%20Analyst%20%7C%20SOC%20Operations%20%7C%20Threat%20Detection%20%7C%20Incident%20Response&descAlignY=70" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&size=18&pause=900&color=60A5FA&center=true&vCenter=true&width=900&lines=Blue-Team+Mindset+%E2%80%A2+Detection-Driven+Workflows;SOC+Investigations+%E2%80%A2+Log+Analysis+%E2%80%A2+Incident+Response;SIEM+Practice+%E2%80%A2+MITRE+ATT%26CK+Mapping+%E2%80%A2+Practical+Labs;Building+Recruiter-Ready+Security+Projects" alt="Typing Animation" />
</p>

<p align="center">
  <a href="https://komarev.com/ghpvc/?username=mnv1851&style=flat-square&color=3b82f6">
    <img src="https://komarev.com/ghpvc/?username=mnv1851&style=flat-square&color=3b82f6" alt="Profile Views" />
  </a>
  <a href="https://github.com/mnv1851?tab=followers">
    <img src="https://img.shields.io/github/followers/mnv1851?label=Followers&style=flat-square&color=ef4444" alt="Followers" />
  </a>
  <a href="https://github.com/mnv1851">
    <img src="https://img.shields.io/badge/Status-Active-22c55e?style=flat-square" alt="Status" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/manav-sadyora/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-1d4ed8?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://tryhackme.com/p/Manav.Sadyora">
    <img src="https://img.shields.io/badge/TryHackMe-Profile-ef4444?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe" />
  </a>
  <a href="https://github.com/mnv1851">
    <img src="https://img.shields.io/badge/GitHub-Portfolio-0b1020?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<p align="center">
  <a href="https://tryhackme.com/p/Manav.Sadyora">
    <img src="https://tryhackme-badges.s3.amazonaws.com/Manav.Sadyora.png" alt="TryHackMe Badge" />
  </a>
</p>

---
## Elevator Pitch

[![Watch my Elevator Pitch](https://img.youtube.com/vi/M_Ddwobxjm4/hqdefault.jpg)](https://youtu.be/M_Ddwobxjm4)

Click the thumbnail above to watch my elevator pitch.


---
## 𝗔𝗯𝗼𝘂𝘁

I am a cybersecurity specialist focused on SOC and Security analysis, blue teaming, and incident investigation.

I recently earned the CompTIA Security+, Microsoft AZ-900 certification, and continue to strengthen my skills through hands-on labs, SIEM investigations, malware analysis practice, and detection-oriented security projects. I hold a Bachelor’s in Computer Applications from Chandigarh University and I am currently pursuing a MAS in Computer Security and Forensic Administration at Fairleigh Dickinson University, Vancouver, Canada.

I have over 1.4k subscriber on youtube , where i document my cybersecurity skills, labs, projects, and journey.

I am also ranked in the Top 1% on TryHackMe and hold the exclusive SAL1 (Security Analyst Level 1) certification.

My portfolio is built with one purpose: to demonstrate job-ready SOC capability through real artifacts—detections, timelines, logs, SIEM alerts, and structured write-ups.



---

## OBJECTIVE - My Sole Purpose ;)

<p align="center">
  <img src="https://img.shields.io/badge/SOC%20Monitoring-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/Threat%20Detection-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/Incident%20Response-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/Log%20Analysis-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/SIEM%20Investigations-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-0b1020?style=for-the-badge&labelColor=ef4444" />
</p>

<p align="center"><i>Clean detections • Clear timelines • Strong documentation • SOC-ready thinking</i></p>

---

## 𝗙𝗲𝗮𝘁𝘂𝗿𝗲𝗱 𝗣𝗿𝗼𝗷𝗲𝗰𝘁

### SOC SSH Brute-Force Detection → ShadowSOC v1 (AI-Assisted Investigation)

**Wazuh SIEM · Python · LangGraph · Ollama · Qwen3 4B · Linux**

Built an SSH attack-detection and investigation lab, then extended it with a **controlled, AI-assisted SOC triage workflow**. The project demonstrates the progression from detecting authentication attacks to retrieving, validating, and interpreting the resulting security evidence.

**Phase 1 — Detection & SOC investigation**
- Simulated SSH brute-force activity against an Ubuntu lab host using Hydra.
- Analyzed Linux authentication logs, created custom Bash detections, and investigated Wazuh alerts.
- Correlated authentication events and mapped password-guessing behavior to **MITRE ATT&CK T1110**.

**Phase 2 — ShadowSOC v1: Evidence-grounded AI triage**
- Developed Python tools to search existing Wazuh Indexer alerts using a dedicated, restricted search identity with **TLS certificate verification**.
- Built a **three-node LangGraph workflow**: retrieve evidence → validate sample-scoped facts → draft a structured assessment with locally hosted **Qwen3 4B**.
- Calculated alert counts and timestamps in Python rather than relying on LLM arithmetic.
- Implemented **zero-alert safe stopping**, API failure handling, constrained JSON output, and removal of untrusted free-text log descriptions before model analysis.
- Documented security boundaries, offline tests, and known limitations; the model does **not** autonomously execute investigation or remediation tools.

**Historical lab evidence:** A query returned **300 matching SSH failure-class alerts** and **2 successful-authentication alerts**. Python calculated a **42m 25.621s gap between selected samples**. This does **not** establish a complete timeline or confirm unauthorized access.

**Explore the project:**
- [Original SSH Detection & Investigation Lab](https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh)
- [ShadowSOC v1 — Code, Architecture & Setup](https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/tree/main/shadowsoc)
- [ShadowSOC Security Tests & Evidence](https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/blob/main/shadowsoc/docs/test-evidence.md)

### Project Evidence

<p align="center">
  <a href="https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/blob/main/screenshots/Detection/wazuh-dashboard.jpeg">
    <img src="https://raw.githubusercontent.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/main/screenshots/Detection/wazuh-dashboard.jpeg" width="47%" alt="Wazuh dashboard showing SSH detection evidence" />
  </a>
  <a href="https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/blob/main/shadowsoc/docs/screenshots/workflow-report.png">
    <img src="https://raw.githubusercontent.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/main/shadowsoc/docs/screenshots/workflow-report.png" width="47%" alt="ShadowSOC three-node LangGraph execution and Qwen3 assessment" />
  </a>
</p>

<p align="center"><sub>Wazuh SSH detection (left) · ShadowSOC AI-assisted investigation (right). Click to enlarge.</sub></p>

<p align="center">
  <a href="https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/blob/main/shadowsoc/docs/architecture.svg">
    <img src="https://raw.githubusercontent.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/main/shadowsoc/docs/architecture.svg" width="85%" alt="ShadowSOC architecture: Wazuh evidence retrieval, deterministic validation, local Qwen3 assessment and human review" />
  </a>
</p>

---

## 𝗣𝗿𝗼𝗷𝗲𝗰𝘁𝘀

| Project | What it proves | Link |
|---|---|---|
| CloudSec Identity Lab – Microsoft Entra ID + Sentinel | Identity security + KQL detection engineering + Sentinel analytics rules + incident investigation + RBAC/MFA + cost governance | https://github.com/mnv1851/CloudSec-Identity-Lab |
| Snort XSS Detection Lab | Creating IDS snort rule to tune alert based on cross site scripting | https://github.com/mnv1851/Snort-XSS-Detection-Lab/blob/main/ReadMe.md|
| SOC Alert Triage Classifier using Azure AI Foundry | AI-assisted alert triage + security text classification + Azure deployment workflow | https://github.com/mnv1851/soc-alert-triage-classifier-azure |
| SOC SSH Brute Force Detection Lab (Wazuh) | Detection engineering + investigation workflow + MITRE mapping | https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh|
| Malware Analysis - FLARE VM | Reverse engineering practice + analysis discipline | https://github.com/mnv1851/MalwareAnalysis-FlareVM |
| Splunk Firewall Dashboard | Log visualization + monitoring mindset | https://github.com/mnv1851/Splunk-Firewall-Dashboard |

---

## SOC-style documentation: 𝗣𝗹𝗮𝘆𝗯𝗼𝗼𝗸𝘀 & 𝗪𝗿𝗶𝘁𝗲𝘂𝗽𝘀

### Incidents I've handled and created writeups + playbooks
| Incidents | What it proves | Writeups | Playbooks |
|---|---|---|---|
| Phishing Investigation Writeup | identify the real attack path among noisy phishing activity, and maintain strong analyst accuracy under time pressure. | https://github.com/mnv1851/TryHackMe-SOC-Simulation-Write-Up-Phishing-Unfolding | https://github.com/mnv1851/TryHackMe-SOC-Simulation-Write-Up-Phishing-Unfolding/blob/main/Phishing-Playbook.md |
| SSH Brute Force Investigation Writeup | detect, analyze, and report SSH brute-force attacks in a SOC-style workflow. | https://github.com/mnv1851/soc-ssh-bruteforce-detection-wazuh/blob/main/4-incident-report/README.md | https://github.com/mnv1851/SSH-Brute-Force-and-Privilege-Escalation-Incident-Response-Playbook |
  

<p align="center"><i>Playbooks and writeups are designed to demonstrate analyst thinking, triage workflow, and documentation quality.</i></p>

---

## Experience

<table>
  <tr>
    <td><b>Role</b></td>
    <td><b>Organization / Platform</b></td>
    <td><b>Highlights</b></td>
  </tr>
  <tr>
    <td>CTF / Lab Practitioner</td>
    <td><a href="https://tryhackme.com/p/Manav.Sadyora">TryHackMe</a></td>
    <td>Practical labs, security problem-solving, attack/defense concepts, investigation exercises</td>
  </tr>
  <tr>
    <td>Cyber-Aware Data Entry Operator</td>
    <td><a href="https://www.linkedin.com/in/manav-sadyora/details/experience/">Chandigarh University</a></td>
    <td>Operational discipline, data handling, process awareness, security-conscious execution</td>
  </tr>
</table>

---

## 𝗧𝗼𝗼𝗹𝘀, I use (Red/Blue Stack)

<p align="center">
  <img src="https://img.shields.io/badge/SIEM%20%7C%20Wazuh-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/SIEM%20%7C%20Splunk-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/SIEM%20%7C%20Elastic-0b1020?style=for-the-badge&labelColor=1d4ed8" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Network%20%7C%20Wireshark-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/Network%20%7C%20Zeek-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/IDS%20%7C%20Suricata-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/IDS%20%7C%20Snort-0b1020?style=for-the-badge&labelColor=ef4444" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Endpoint%20%7C%20MDE-0b1020?style=for-the-badge&labelColor=1d4ed8" />
  <img src="https://img.shields.io/badge/DFIR%20%7C%20Velociraptor-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/DFIR%20%7C%20Autopsy-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/DFIR%20%7C%20Volatility-0b1020?style=for-the-badge&labelColor=ef4444" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Malware%20%7C%20REMnux-0b1020?style=for-the-badge&labelColor=ef4444" />
  <img src="https://img.shields.io/badge/Malware%20%7C%20FLARE%20VM-0b1020?style=for-the-badge&labelColor=ef4444" />
</p>


---

## 𝗖𝗲𝗿𝘁𝗶𝗳𝗶𝗰𝗮𝘁𝗶𝗼𝗻𝘀

[![CompTIA Security+](https://img.shields.io/badge/CompTIA-Security%2B-red?style=for-the-badge&logo=comptia&logoColor=white)](https://www.credly.com/badges/6c590cea-076d-4c99-ab7b-0606612ace80/public_url)

[![AZ-900](https://img.shields.io/badge/AZ--900-Azure%20Fundamentals-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/users/manav-9625/credentials/fe862cfd080bad11?ref=https%3A%2F%2Fwww.linkedin.com%2F)

<p>
  <a href="https://www.credly.com/badges/53a618a4-dd2d-428d-a173-8c34162bfcab">
    <img src="https://img.shields.io/badge/SAL1%20(TryHackMe)-ef4444?style=for-the-badge&logo=tryhackme&logoColor=white" alt="SAL1 Badge" />
  </a>
</p>

---
## 𝗔𝗻𝗮𝗹𝘆𝘁𝗶𝗰𝘀

<p align="center">
  <img src="https://streak-stats.demolab.com?user=mnv1851&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---


<p align="center">
  <img src="https://raw.githubusercontent.com/mnv1851/mnv1851/output/snake.svg" alt="snake animation" />
</p>

---

## 𝗥𝗲𝘀𝗲𝗮𝗿𝗰𝗵

- Cybersecurity Awareness Training on Employees  
  https://github.com/mnv1851/cybersecurity-awareness-training-on-employees

---

## 𝗖𝗼𝗻𝗻𝗲𝗰𝘁

- LinkedIn: https://www.linkedin.com/in/manav-sadyora/  
- TryHackMe: https://tryhackme.com/p/Manav.Sadyora  

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1020,50:1d4ed8,100:ef4444&height=120&section=footer" width="100%" />
</p>

<p align="center">
  <b>“Security is not a product, but a process.”</b> — Bruce Schneier
</p>

