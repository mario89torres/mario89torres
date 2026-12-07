<div align="center">

# Mario Alberto Torres Cruz

**AI Systems Engineer & AI Agent Orchestrator — LLMs · Agentic RAG · Real-Time Data & MLOps**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mario--torres--toiram-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/mario-torres-toiram)
[![Email](https://img.shields.io/badge/Email-mario89torres%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mario89torres@gmail.com)

**💬 [Chat with my CV agent](https://toiram-mario-torres-cv-agent.hf.space)** — ask about my experience in English or Spanish; it answers only from my public CV. · **📊 [Live RAG demo](https://huggingface.co/spaces/toiram/meridian-financial-rag-agent)**

**English C1 (TOEFL iBT 110/120)** · Spanish Native · Mexico City / Hidalgo, Mexico (`GMT-6`) · Open to **AI Systems Engineer**, **AI Agent Orchestrator** & **MLOps** roles (Remote / Hybrid / On-Site)

</div>

---

## Engineering Thesis

> **AI builds and diagnoses; humans govern and decide.**

AI Systems Engineer with **12+ years** in systems, industrial control, and IoT engineering and **6+ years** shipping production Full-Stack software, **LLM agents**, **RAG** architectures, and real-time **MLOps** pipelines across teams in the United States, Japan, and Mexico.

```mermaid
flowchart LR
    H["Human Architect - Hypotheses and Rollback"] --> G
    subgraph G["Deterministic Agentic Harness"]
        C["Context Contracts - AGENTS.md and SKILL.md"]
        K["Pre/Post-ToolUse Hooks - Risk Guards and TypeScript Checks"]
        W["Isolated Execution - 14+ Git Worktrees and Read-Only MCP"]
    end
    G --> P["Production Pipelines - LLMs, RAG, SQLite WAL, FastAPI"]
    P --> E["Out-of-Sample Evaluation - Walk-Forward, 85K+ Controls, CUSUM"]
    E -->|"Verified Evidence Only"| H
```

---

## Selected Systems (Public Repositories & Private Production Architecture)

| System | Visibility | Focus & Verified Outcomes | Stack |
| :--- | :--- | :--- | :--- |
| [**`ai-governance-harness-toolkit`**](https://github.com/mario89torres/ai-governance-harness-toolkit) | Public Repository | Deterministic `Pre/Post-ToolUse` guardrails (`AGENTS.md`), Shannon devigging, Monte Carlo ruin simulator, and `CUSUM` drift radar. | `Node.js` · `Python` |
| [**`enterprise-financial-rag-agent`**](https://github.com/mario89torres/enterprise-financial-rag-agent) | Public · [**Live demo**](https://huggingface.co/spaces/toiram/meridian-financial-rag-agent) | Investor-relations **RAG** agent: hybrid retrieval (`Chroma` + `BM25`, RRF), evidence guardrail that abstains instead of guessing, calculator tool, and a 20-question evaluation in CI. | `Python` · `Chroma` · `BM25` · `Gemini` · `Streamlit` |
| [**`conversational-cv-agent`**](https://github.com/mario89torres/conversational-cv-agent) | Public · [**Chat with it**](https://toiram-mario-torres-cv-agent.hf.space) | Recruiter chat grounded only in my public CV: Open Responses API (`/v1/responses`) with real token streaming, A2A agent card, prompt-injection defenses, per-IP and daily limits, `Pytest` contract tests. | `FastAPI` · `Gemini` · `Docker` |
| [**`agentic-docs-as-code-compiler`**](https://github.com/mario89torres/agentic-docs-as-code-compiler) | Public Repository | Deterministic `HTML/SVG → PDF` compiler with XMP/TOC bookmarks and binary layout & typography auditing. | `Playwright` · `PyMuPDF` |
| [**`pmbtc-quant`**](https://github.com/mario89torres/pmbtc-quant) | Public Repository | Research framework for 15-min BTC prediction markets: live Chainlink/Binance/order-book data, probability models, and Bonferroni-corrected backtests, including finding and replacing a simulator that could not lose money. | `Node.js` · `Python` · `SQLite` |
| **GuardiasEscolares PRO** | Private Production | Offline-first PWA workforce scheduler (*GuardiasEscolares PRO*) with constraint satisfaction and `.ics` export. | `JavaScript` · `PWA` |
| **Momio Justo Lab — Telemetry Engine** | Private Production | 24/7 store (`47.5M+` rows / `22.8 GB` SQLite WAL), `80.5K+` walk-forward samples, `85K+` controls, `39.3K+` latency probes, `364+` NLP catalogs, and `BBC micro:bit V2` dead-man switch. | `TypeScript` · `MCP` |

---

## Architectural Decisions & Engineering Trade-Offs

| Engineering Challenge | Decision Implemented | Measured Impact / Rationale |
| :--- | :--- | :--- |
| **Autonomous agent risk mutations** | Enforced deterministic Node.js `Pre/Post-ToolUse` hooks plus `AGENTS.md` contracts and `shadow` / `veto` model governance. | Prevents uncalibrated confidence from scaling exposure and blocks silent fallback constants before merge. |
| **Synchronous DB event-loop stalls** | Built dedicated R/W queues, time-boxed incremental pruning, and stuck-task watchdogs on `22.8 GB` SQLite WAL (`47.5M+` rows). | Sustained sub-second live responsiveness on a single-node 24/7 host without premature distributed-cluster overhead. |
| **Selection bias & latency illusions** | Logged an `85K+` rejected-candidate control group alongside `39.3K+` live execution probes (`+10s/+30s/+60s`) and sequential `CUSUM` drift radars. | Separated genuine out-of-sample signal from latency-frozen artifacts and train/serve feature skew. |

<details>
<summary><strong>Inspect sample constitutional guardrail contract (AGENTS.md &amp; PreToolUse pattern)</strong></summary>

```markdown
# Hard Governance Boundaries (Non-Negotiable)
- AI builds, tests, and diagnoses; never activates autonomous decision modes without human audit.
- PreToolUse hook blocks forbidden runtime risk flags in production .env files (exit code 2).
- PostToolUse hook recompiles modified TypeScript sources and returns compiler errors to the agent loop.
- All statistical audits run read-only against compact tables (sqlite-ro MCP / URI mode=ro); full-table scans prohibited.
- Every candidate signal requires out-of-sample walk-forward evaluation, block-bootstrap CI, and an explicit rollback path.
```

</details>

---

## Experience Snapshot

| Role | Organization | Years |
| :--- | :--- | :--- |
| Founder · Principal AI Systems Architect | Momio Justo Lab · real-time sports-market data & AI | 2026 – Present |
| Lead Full-Stack & AI Systems Developer | Innova Schools · institutional & EdTech platforms | 2025 – Present |
| AI Engineer | Circle Armored (Armored Alliance) · California, USA (remote) | 2021 – 2022 |
| AI & Robotics R&D Engineer · Technical Scrum Master | Mirai Innovation Research Institute · Osaka, Japan | 2020 – 2022 |
| Founder & CEO · Lead Systems Architect (incl. technical sales) | ST Móvil · IoT & automated security | 2015 – 2023 |
| Control Systems & Automation Engineer | CARSO Infraestructura · Túnel Emisor Oriente | 2014 – 2017 |

---

## Publications

- [**_La IA Construye, el Humano Decide_**](https://www.amazon.com.mx/dp/B0HDY9NYZ5) *(AI Builds, The Human Decides — Vol. I, Amazon KDP Print & Kindle):* Engineering field manual on Human-in-the-Loop AI governance, probability calibration collapse, counterfactual controls, and live execution latency across `22.8 GB` of real-time market data.
- [**_El Partido que No Ves_**](https://www.amazon.com.mx/dp/B0HLJZFYX1) *(The Hidden Game — Vol. II, Amazon KDP Print & Kindle):* Empirical spatial-temporal telemetry investigation analyzing `127.8K+` live snapshots and `32.8K+` physical vs. simulated events.
- [**Challenges of Smart Cities: How Smartphone Apps can Improve the Safety of Women**](https://doi.org/10.1109/ICSGSC50906.2020.9248546) — Z. A. Montiel Fernández, M. A. Torres Cruz, J. Hidalgo Morgan, C. I. Peñaloza. *4th International Conference on Smart Grid and Smart Cities (ICSGSC 2020)*, Osaka, Japan. IEEE, 2020.

---

## Credentials & Contact

- **Education & Global R&D:** B.S. in Mechatronics Engineering (Universidad La Salle Pachuca · SEP `11416307`) · Former AI & Robotics R&D Engineer & Technical Scrum Master at Mirai Innovation Research Institute (Osaka, Japan — 5 parallel R&D teams, 100% on-time delivery across a 15-hour time zone gap).
- **Direct Contact:** [LinkedIn](https://linkedin.com/in/mario-torres-toiram) · [mario89torres@gmail.com](mailto:mario89torres@gmail.com)
