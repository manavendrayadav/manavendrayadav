<div align="center">

```
███╗   ███╗ █████╗ ███╗   ██╗ █████╗ ██╗   ██╗███████╗███╗   ██╗██████╗ ██████╗  █████╗
████╗ ████║██╔══██╗████╗  ██║██╔══██╗██║   ██║██╔════╝████╗  ██║██╔══██╗██╔══██╗██╔══██╗
██╔████╔██║███████║██╔██╗ ██║███████║██║   ██║█████╗  ██╔██╗ ██║██║  ██║██████╔╝███████║
██║╚██╔╝██║██╔══██║██║╚██╗██║██╔══██║╚██╗ ██╔╝██╔══╝  ██║╚██╗██║██║  ██║██╔══██╗██╔══██║
██║ ╚═╝ ██║██║  ██║██║ ╚████║██║  ██║ ╚████╔╝ ███████╗██║ ╚████║██████╔╝██║  ██║██║  ██║
╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝  ╚═══╝  ╚══════╝╚═╝  ╚═══╝╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝
```

### Security Engineer → Architect &nbsp;|&nbsp; Automation Builder &nbsp;|&nbsp; AI/LLM Security &nbsp;|&nbsp; ICS/OT

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/manavendrayadav)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:manavendrayadav2@gmail.com)
[![Linktree](https://img.shields.io/badge/Linktree-43E55E?style=flat-square&logo=linktree&logoColor=white)](https://linktr.ee/manavendra)
[![Admytek](https://img.shields.io/badge/Admytek-admytek.in-0D1117?style=flat-square&logo=googlechrome&logoColor=white)](https://admytek.in)
[![ICSORA](https://img.shields.io/badge/ICSORA-OT%20Training%20Platform-FF6B35?style=flat-square)](https://icsora.admytek.in/)
[![Profile Views](https://komarev.com/ghpvc/?username=manavendrayadav&label=Profile+Views&color=0e75b6&style=flat-square)](https://github.com/manavendrayadav)

</div>

---

## Who I Am

**(ISC)² SSCP-certified Security Engineer** building toward **Security Architect** — 4+ years hardening enterprise-scale infrastructure at **Norsk Hydro**, a global industrial company operating across **40+ countries** in a post-LockerGoga environment.

I don't just run tools. I build the pipelines, the platforms, and the detections that make security work at scale — then I ship them as open-source tools for the community.

```
Current focus:   Enterprise Security Architecture · SIEM Engineering · AI/LLM Security · ICS/OT
Next milestone:  Security Architect — designing systems, not just operating them
Open to:         Security Architect · Senior SecEng · Security Automation Consulting
```

---

## Impact at Norsk Hydro (40+ Countries, 5,000+ Servers)

| What I Built | Measurable Outcome |
|---|---|
| Serverless SOAR: Purview DLP → Azure Functions → ServiceNow | **~70% reduction** in duplicate incident tickets via Azure Table Storage dedup |
| Python/Streamlit → Rapid7 → ServiceNow automation | **~1,500 min/month** of manual ticketing eliminated — hours to seconds |
| Advanced KQL + SPL detection engineering | **~40% reduction** in Mean Time to Identify critical findings |
| Splunk SIEM coverage across global server fleet | **>99% log coverage** maintained across 40+ country estate |
| Security posture management across 5,000+ servers | **30% improvement** in security KPI attainment |
| Claroty SRA/EMC Zero Trust on global ICS/OT sites | **Zero unauthorized remote-access incidents** post-deployment |
| PowerShell automation: endpoint hardening + software deployment | **~50% reduction** in deployment time |

**Recognition:** 🏅 Norsk Hydro GBS Star Award 2025 — Top Individual Contributor, Global Business Services

---

## Projects

### 🔴 [Zscaler RAG Incident Helper](https://github.com/manavendrayadav/zscaler-incident-helper)
> Self-hosted RAG system for Zscaler incident resolution. Describe an incident in plain English — receive structured Root Cause Analysis, resolution steps, and source links grounded in 4,100+ crawled Zscaler help pages.

- **Hybrid retrieval:** dense + sparse vectors (BAAI/bge-m3 + BM25) with cross-encoder re-ranking
- **5 LLM providers:** Groq · OpenAI · Anthropic · OpenRouter · Ollama — swap at query time, zero vendor lock-in
- **Local embeddings** baked into Docker image — zero embedding API cost
- **One-command deploy** via Docker Compose with OpenAI-compatible API
- **Vision-capable log analysis** with automatic ZIA/ZPA/ZDX product detection

`Python` · `FastAPI` · `Qdrant` · `Docker` · `RAG` · `LLM` · `Vector Databases` · `Crawl4AI`

---

### 🟠 [DVLA-VITE — Damn Vulnerable LLM Agent](https://github.com/manavendrayadav/DVLA-VITE)
> Production-grade LLM vulnerability CTF platform simulating a government vehicle enquiry system. Demonstrates real-world attack classes from OWASP LLM Top 10 2025.

- Engineered attack labs: Prompt Injection · Sensitive Data Disclosure · Excessive Agency attacks
- Defensive controls: semantic filtering · PoLP API tokenization · containerized prompt guardrails
- Bridges gap between theoretical AI security concepts and practical exploitation/defense

`React` · `Vite` · `Python` · `Docker` · `LangChain` · `OWASP LLM 2025`

---

### 🟡 [ICSORA — Interactive OT Security Training Platform](https://icsora.admytek.in/)
> Simulation platform replicating industrial attack scenarios for hands-on defender training. Covers 7 ICS protocols, MITRE ATT&CK for ICS, IEC 62443 controls, and 5 real industry incident scenarios.

- Realistic ICS/OT attack paths with operational visibility
- Bridges theoretical OT knowledge into applied operational capability
- Free to use, no sign-up required

`React 18` · `TypeScript` · `D3.js` · `Zustand` · `Supabase` · `ICS/OT`

---

### 🟢 [vuln-ticket-automator](https://github.com/manavendrayadav/vuln-ticket-automator)
> Bulk vulnerability ticketing to ServiceNow via REST API. Replaced 1,500+ min/month of manual work.

`Python` · `Streamlit` · `Pandas` · `ServiceNow REST API`

---

### 🔵 [splunk-uf-installer](https://github.com/manavendrayadav/splunk-uf-installer)
> Automated Splunk Universal Forwarder deployment across Windows Server and Linux — OS detection, gMSA config, service management.

`PowerShell` · `Bash`

---

### 📊 [OWASP LLM Top 10 Presentation](https://github.com/manavendrayadav/OWASP_LLM_Top10_Presentation)
> 23-slide security awareness deck mapping OWASP LLM Top 10 attack vectors to enterprise defensive controls.

`Security Education` · `PptxGenJS`

> **Coming soon:** `splunk-security-toolkit` · `zscaler-policy-auditor` · `windows-hardening-scripts`

---

## Core Technical Stack

**Detection & SIEM**
```
Splunk ES (SPL, dashboards, alerting, log onboarding)  ·  KQL  ·  Syslog-ng
Secureworks Taegis XDR  ·  Rapid7 InsightVM  ·  CrowdStrike Falcon
```

**Cloud & Infrastructure**
```
Azure (Functions v2, Table Storage, Key Vault, Purview, Defender)
AWS  ·  GCP  ·  Aviatrix Multicloud  ·  Microsoft Purview DLP
```

**Zero Trust & Network**
```
Zscaler ZIA / ZPA / ZDX  ·  Palo Alto NGFW  ·  Zscaler ZTCA
```

**ICS/OT Security**
```
Claroty SRA & EMC  ·  MITRE ATT&CK for ICS  ·  IEC 62443  ·  CIE 401 Certified
```

**Security Automation**
```
Python  ·  FastAPI  ·  Streamlit  ·  Azure Functions  ·  PowerShell  ·  Bash
ServiceNow REST APIs  ·  Docker  ·  GitHub CI/CD
```

**AI/LLM Security**
```
RAG Architecture  ·  Prompt Injection Defense  ·  LLM Input Validation
Sensitive Data Protection  ·  OWASP LLM Top 10 2025  ·  Vector Databases
```

---

## Certifications

| Certification | Issuer |
|---|---|
| SSCP — Systems Security Certified Practitioner | (ISC)² |
| CC — Certified in Cybersecurity | (ISC)² |
| Zero Trust Certified Architect (ZTCA) | Zscaler |
| ZIA Certified Administrator | Zscaler |
| ZDX Administrator | Zscaler |
| Claroty Certified Implementation Engineer (CIE 401) | Claroty |
| CrowdStrike Falcon 200 Administrator | CrowdStrike |
| Splunk Certified Admin + Power User + Cybersecurity Defense Analyst | Splunk |
| AZ-900 Azure Fundamentals + SC-900 Security, Compliance & Identity | Microsoft |
| Multicloud Network Associate | Aviatrix |
| ITIL Foundation | Axelos |
| Digital Forensics / Ethical Hacking / Network Defense Essentials | EC-Council |

*SC-500 in progress*

---

## GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=manavendrayadav&theme=tokyonight" width="100%" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=manavendrayadav&theme=tokyonight" width="49%" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=manavendrayadav&theme=tokyonight" width="49%" />
</div>

---

<div align="center">
  <em>Security is only as strong as the systems you build to enforce it.</em>
  <br><br>
  <a href="https://linkedin.com/in/manavendrayadav"><img src="https://img.shields.io/badge/LinkedIn-Let's%20Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  &nbsp;
  <a href="mailto:manavendrayadav2@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20In%20Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>
