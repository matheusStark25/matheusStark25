<div align="center">

# 👋 Hi, I'm Matheus Assis

**Software Engineer (AI / Backend) | Safe LLM agents for finance & personal data**

*I solve problems the way a business owner would — with strategic vision, accountability, and a drive for real impact.*

🎯 **Open to Software Engineer and AI Engineer roles** · remote worldwide or relocation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=1400&color=58A6FF&center=true&vCenter=true&width=640&height=44&lines=Software+Engineer+%28AI+%2F+Backend%29;I+build+AI+agents+you+can+trust+with+money;The+LLM+decides.+Deterministic+code+does+the+math.;1%2C400%2B+automated+tests+%C2%B7+public+code">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=1400&color=0969DA&center=true&vCenter=true&width=640&height=44&lines=Software+Engineer+%28AI+%2F+Backend%29;I+build+AI+agents+you+can+trust+with+money;The+LLM+decides.+Deterministic+code+does+the+math.;1%2C400%2B+automated+tests+%C2%B7+public+code" alt="Software Engineer (AI / Backend). I build AI agents you can trust with money. The LLM decides; deterministic code does the math." />
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-assismatheus-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/assismatheus)
[![Email](https://img.shields.io/badge/Email-matheus.assis51-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:matheus.assis51@gmail.com)
[![GitHub](https://img.shields.io/badge/Github-matheusStark25-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/matheusStark25)

<img src="https://komarev.com/ghpvc/?username=matheusStark25&style=for-the-badge&color=0A66C2" alt="Profile Views" />

</div>

| 🧭 Level | 🚀 Built | 🌍 Time zone | 💬 English |
|:---:|:---:|:---:|:---:|
| 5 years in tech roles,<br>1 year building AI systems | Payroll AI, solo:<br>1,400+ tests, RAG, MCP | UTC-3 · 6–8 h overlap<br>with US East | C1 reading and listening<br>B1 speaking |

---

### 🧭 About Me

- 🔭 I'm a **Software Engineer (AI / Backend)**, building LLM agents that are safe to trust with money and personal data
- 🧠 I approach every challenge with a **business-owner mindset** — I don't just write code, I solve the *right* problems
- 🤖 Specialized in **AI agents, LLM tool calling, MCP servers, multi-agent architectures and RPA with a human in the loop**
- 🌍 Based in **Minas Gerais, Brazil (UTC-3)** — open to **remote opportunities worldwide** and **relocation**
- 🎓 B.S. in Information Systems at Anhanguera Educacional (2024–2027)
- 📜 [AWS Academy Graduate – Generative AI Foundations](https://www.credly.com/badges/311d10f3-dbf3-4368-9633-f3136589656e) (2026)
- 💬 Languages: **Portuguese** (native) · **English** (C1 reading and listening · B1 speaking, improving every day)
- ⚡ Fun fact: I came from logistics. One of my first Python exercises calculated vacation pay with floats; in 2026 I built, solo, a payroll AI where being **50 cents off counts as a bug**

---

### 🚀 Featured Projects

<div align="center">

[![Sovereign Accounting Agent](https://img.shields.io/badge/★_Sovereign_Accounting_Agent-View_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/matheusStark25/sovereign-accounting-agent)

[![CI](https://img.shields.io/github/actions/workflow/status/matheusStark25/sovereign-accounting-agent/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white)](https://github.com/matheusStark25/sovereign-accounting-agent/actions)
![Tests](https://img.shields.io/badge/tests-1%2C400%2B-22C55E?style=flat-square&logo=pytest&logoColor=white)
![Payroll test cases matched to the cent](https://img.shields.io/badge/payroll_test_cases_to_the_cent-682%2F682-16A34A?style=flat-square)
![Document types](https://img.shields.io/badge/document_types-27-3B82F6?style=flat-square)
![LLM tools](https://img.shields.io/badge/LLM_tools-6-8B5CF6?style=flat-square)
![MCP tools](https://img.shields.io/badge/MCP_tools-13-1C1C1C?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Amounts computed by the LLM](https://img.shields.io/badge/amounts_computed_by_the_LLM-0-F59E0B?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-64748B?style=flat-square)

</div>

> **Multi-agent AI platform for Brazilian payroll and accounting**, built solo in 2026: architecture, security, tests, CI and the interface.
>
> The domain is Brazilian payroll; the engineering is universal. Tool calling over deterministic code, guardrails, PII pseudonymization and a tamper-evident audit trail apply anywhere a wrong number costs money: fintech, insurance, healthcare, legal.

> [!IMPORTANT]
> **The rule behind it: the LLM never does the math.** It picks one of 6 tools (function calling), and a deterministic decimal engine computes every amount with the official tables. Missing data means ask or refuse, never guess.

#### 🎯 Who it's for

| 🏢 Accounting firms & business owners | 💻 Developers | 🤝 Recruiters |
|---|---|---|
| Severance, vacation pay, 13th salary, payroll, pró-labore, DAS-MEI and late DARF to the cent, with the official tables. It checks the documents a company sends and reconciles the payroll against the FGTS, GPS and IRRF slips. | LLM tool calling over a deterministic Decimal engine, multi-agent document intake with an evidence rule, layered prompt-injection defense, Celery/Redis queues, Docker Compose and a 5-job CI with security scans. | One person, end to end, in public. Every claim on this page can be checked in the code, the 1,000+ tests and the CI. |

#### ⚙️ How it works

```mermaid
flowchart TD
    A["💬 Chat · 🎙️ Voice · 📄 Document"] --> B["🛡️ Guardrails<br/>injection screening<br/>CPF/CNPJ → placeholders"]
    B --> C{"🤖 LLM picks<br/>1 of 6 tools"}
    C -- "data missing" --> D["❓ Ask or refuse<br/>never guess"]
    C -- "tool call" --> E["🧮 Decimal engine<br/>official tables"]
    E --> F["📑 Statement + PDF<br/>HMAC audit trail"]
    classDef entrada fill:#1f2937,stroke:#9ca3af,color:#ffffff
    classDef protecao fill:#7c2d12,stroke:#fb923c,color:#ffffff
    classDef ia fill:#4c1d95,stroke:#a78bfa,color:#ffffff
    classDef motor fill:#14532d,stroke:#4ade80,color:#ffffff
    classDef parada fill:#78350f,stroke:#fbbf24,color:#ffffff
    classDef saida fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    class A entrada
    class B protecao
    class C ia
    class D parada
    class E motor
    class F saida
```

<details>
<summary><b>🧩 See all features</b> (architecture, security, RPA, calculations, voice, observability)</summary>
<br>

| Feature | Details |
|---------|---------|
| 🤖 **Multi-Agent Architecture** | TaxAgent, ValidationAgent, ReconciliationAgent, ComplianceAgent and RPAAgent, coordinated by an orchestrator that chains up to 10 steps |
| 🧠 **7-State Intelligence FSM** | Collecting context → processing → validating → calculating → finalizing, plus waiting for input and extraction failure |
| 📄 **Document Intake (27 types)** | Payslips, TRCT, tax slips, SPED files, NF-e and eSocial XMLs. Worker, reviewer and corrector agents accept a value only if it appears in the source text |
| 🤖 **RPA with a Human in the Loop** | Playwright bots for FGTS, PGMEI and NF-e that pause for a person at CAPTCHAs; SEFAZ SOAP web service over mTLS |
| 📊 **Financial Calculations** | Rescisão, 13º salary, férias, FGTS, INSS, IRRF, payroll, pró-labore, GPS, DAS-MEI and DARF with SELIC |
| 🛡️ **Prompt-Injection Defense** | Input screening (hidden Unicode included), sanitized tool output, canary-based leak detection and quarantine of suspicious documents |
| 🔒 **Security & Privacy** | CPF/CNPJ pseudonymized before any model call, 2FA (TOTP), JWT revocation, RBAC per company, HMAC-SHA256 audit trail, AES-256-GCM, HashiCorp Vault, mTLS and post-quantum crypto |
| 🔌 **MCP Server** | The same tools served over the Model Context Protocol (stdio, no SDK) to Claude Desktop, Cursor and other MCP clients, with the chat's output shielding and PII placeholders |
| 🎙️ **Voice Interface** | Whisper speech-to-text over WebSocket, spoken replies and 2 personas (Maria Helena and Marcos) |
| 📈 **Observability** | Prometheus metrics, Alertmanager alerts and a Grafana dashboard |
| ✅ **Quality & Delivery** | 1,000+ automated tests (unit, API and Playwright end-to-end) and a 5-job GitHub Actions CI with bandit, gitleaks, trivy and pip-audit that boots the full Docker Compose stack |

</details>

<details>
<summary><b>📸 See it running</b> (desktop and phone)</summary>
<br>
<p align="center">
  <img src="https://raw.githubusercontent.com/matheusStark25/sovereign-accounting-agent/main/docs/interface-chat.png" width="68%" alt="Severance statement computed by the engine" />
  <img src="https://raw.githubusercontent.com/matheusStark25/sovereign-accounting-agent/main/docs/interface-celular.png" width="24%" alt="Owner's salary statement on a phone" />
</p>
</details>

#### 🔭 More projects

| Project | What it shows |
|---|---|
| ⚛️ **[QURIOS Engine](https://github.com/matheusStark25/quirios-engine)** · research | A layer between classical and quantum software that decides, with statistics, when quantum is worth it and signs a proof of each run. On two real IBM processors: **93% vs 69%** with quantum memory (McNemar p = 0.00002). 344 tests. |
| 📈 **[Freight-rate prediction](https://github.com/matheusStark25/freight-rate-prediction)** · machine learning | Truckload freight-rate prediction with a data-quality audit, time-based backtests and gradient-boosted trees. |
| 🌱 **[Early projects](https://github.com/matheusStark25/first-projects)** · where it started | JavaScript calculator and cash flow; Python cash flow and vacation pay. Kept as they were. |

---

### 🗺️ My Journey

*From logistics to AI engineering, one step at a time. My early projects are still public, so you can see the whole path.*

| When | Step | What I did |
|:---:|---|---|
| 2015–2017 | 📦 Technical degree in Logistics · SENAC | Operations, deadlines and accountability: still how I work |
| 2021–2022 | 🏫 IT Intern · Escola SENAI de Informática | First responsive web pages (HTML, CSS, JavaScript), algorithms and data analysis |
| 2021–2024 | 🌱 [Early projects](https://github.com/matheusStark25/first-projects) | A calculator and a cash-flow app in JavaScript; cash flow and **vacation pay** in Python |
| 2022–2023 | 👨‍🏫 Python Course Development Assistant · Rede Nowtech | Prepared beginner Python classes and reviewed students' projects for good practices and tests |
| 2023–2025 | 🐍 Back-End Development Assistant (Python) · Senac Minas (remote) | Back-end features in Python and JavaScript, code reviews and tests |
| 2024 | 🎓 B.S. in Information Systems · Anhanguera Educacional | Expected in July 2027 |
| 2026 | 💼 Software Developer (AI & Backend) · 3L Group | Multi-agent AI for Brazilian payroll and accounting |
| 2026 | 🚀 [Sovereign Accounting Agent](https://github.com/matheusStark25/sovereign-accounting-agent) | Built solo: tool calling over a decimal engine, RAG over 12 laws, MCP server, 1,400+ tests and CI |
| Nov 2026 | ⚛️ [QURIOS Engine](https://github.com/matheusStark25/quirios-engine) | Classical–quantum infrastructure, tested on real IBM quantum processors |
| Dec 2026 | 📈 [Freight-rate prediction](https://github.com/matheusStark25/freight-rate-prediction) | Machine learning with a data-quality audit and time-based backtests |
| Dec 2026 | 🔌 Remote MCP connector for Claude and ChatGPT | Launch in progress |

> From a vacation-pay exercise with floats to a payroll engine that matches **682 of 682 test cases to the cent**.

---

### 🕒 Time Zone

I'm in **Brazil (UTC-3)**. I usually work **8:00–17:00 BRT** and can shift to **9:00–18:00** to match US teams. That means real-time overlap with yours:

| Your team is in… | Shared working hours |
|---|:---:|
| US East (New York) | **6–8 h** |
| US West (San Francisco) | 3–5 h |
| UK and Portugal | 4–6 h |
| Central Europe (Berlin, Paris) | 3–5 h |

<sub>The ranges depend on the schedule and on the season: the US and Europe change clocks for daylight saving time, Brazil doesn't.</sub>

---

### 🛠️ Tech Stack

<div align="center">

#### Languages & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

#### AI & LLMs
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logo=groq&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_%28Model_Context_Protocol%29-1C1C1C?style=flat-square&logo=modelcontextprotocol&logoColor=white)

#### Databases & Cache
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

#### DevOps & Observability
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GH Actions](https://img.shields.io/badge/GH_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

#### Security & Infrastructure
![HashiCorp Vault](https://img.shields.io/badge/HashiCorp_Vault-000000?style=flat-square&logo=vault&logoColor=white)
![AES-256-GCM](https://img.shields.io/badge/AES--256--GCM-6B21A8?style=flat-square&logo=keepassxc&logoColor=white)
![2FA (TOTP)](https://img.shields.io/badge/2FA_%28TOTP%29-16A34A?style=flat-square&logo=authy&logoColor=white)
![mTLS](https://img.shields.io/badge/mTLS-0F766E?style=flat-square&logo=letsencrypt&logoColor=white)

#### RPA & Automation
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

#### Tools & IDE
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9ED8?style=flat-square&logo=pytest&logoColor=white)

</div>

---

### 📊 GitHub Stats

<div align="center">

<img width="410" src="https://github-readme-streak-stats.herokuapp.com?user=matheusStark25&theme=github-dark-blue&hide_border=true&background=0D1117&stroke=30363D&ring=58A6FF&fire=58A6FF&currLabel=58A6FF&sideLabels=C9D1D9&dates=C9D1D9" alt="GitHub Streak" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/matheusStark25/matheusStark25/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/matheusStark25/matheusStark25/output/github-snake.svg" alt="Contribution graph being eaten by a snake" />
</picture>

</div>

---

### 🎯 What I Bring to the Table

```
┌─────────────────────────────────────────────────────────────────┐
│  🏢 Business Vision    → I think like a founder, not just a     │
│                          coder. I learned labor and tax law to  │
│                          get the numbers right.                 │
│                                                                 │
│  ⚡ Execution Speed    → From idea to a tested system, solo:    │
│                          architecture, security, CI and UI.     │
│                                                                 │
│  🔒 Security First     → 2FA, RBAC, Vault, mTLS, AES-256-GCM,   │
│                          audit trails: baked in, not bolted on. │
│                                                                 │
│  🧪 Resilience         → Circuit breakers, retry with backoff,  │
│                          queues and 1,400+ tests in CI.         │
│                                                                 │
│  🌐 Global Ready       → Remote-ready (UTC-3), open to          │
│                          relocation. English: C1 reading,       │
│                          B1 speaking, improving every day.      │
└─────────────────────────────────────────────────────────────────┘
```

---

<div align="center">

### 💼 Open to Opportunities

<img src="https://img.shields.io/badge/Available_for-Remote_Work-22C55E?style=for-the-badge&logo=workplace&logoColor=white" />
<img src="https://img.shields.io/badge/Open_to-Relocation-8B5CF6?style=for-the-badge" />
<img src="https://img.shields.io/badge/Available_for-Full_Time-3B82F6?style=for-the-badge&logo=briefer&logoColor=white" />
<img src="https://img.shields.io/badge/Time_zone-UTC--3_%C2%B7_overlaps_US_%26_Europe-F59E0B?style=for-the-badge" />

**Let's build something that matters.**

[![LinkedIn](https://img.shields.io/badge/Connect_on_Linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/assismatheus)
[![Email](https://img.shields.io/badge/Send_an_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:matheus.assis51@gmail.com)

</div>
