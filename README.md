<h1 align="center">Tien Nguyen</h1>

<p align="center">
  <a href="https://www.linkedin.com/in/tiennguyenthithao/"><img src="https://img.shields.io/badge/LinkedIn-tiennguyenthithao-ffd139?style=flat-square&logo=Linkedin&logoColor=ffd139&labelColor=1c1a14&color=1c1a14"></a>
  &nbsp;
  <a href="https://tiennguyentt.github.io/"><img src="https://img.shields.io/badge/Portfolio-tiennguyentt.github.io-ffd139?style=flat-square&logo=githubpages&logoColor=ffd139&labelColor=1c1a14&color=1c1a14"></a>
  &nbsp;
  <a href="https://tiennguyentt.github.io/resume/"><img src="https://img.shields.io/badge/CV-resume-ffd139?style=flat-square&labelColor=1c1a14&color=1c1a14"></a>
</p>

**Focus:** `AI Product Lead` - `AI Product Manager` - `AI Platform PM` - `Technical Product Owner`

Eval-first AI platforms, AI agents, agent orchestration, fintech payments.

AI Product Lead with seven years in product across fintech, payments, insurance and consumer products. I build AI platforms and agentic workflows with an eval-first approach: an agent or model change ships only after it passes LLM evaluation, a human approval gate and a verification gate. At Green SM, an enterprise EV mobility platform in 9 markets, I led product for an agentic operations platform, a model gateway with fail-closed data rules, and AI services for the payment, dispatch and fraud domains. Before that, I led an emergency PCI payment gateway cutover across three live platforms.

I am Lead Product Owner, AI Platforms & Agent Orchestration at Green SM, an enterprise EV mobility platform in 9 markets with 16M monthly active ride-hailing users.

Targeting AI Product Lead, AI Product Manager, AI Platform PM, and Technical Product Owner roles where the work is eval-first AI platforms, AI agents, agent orchestration, and fintech payments.

See [tiennguyentt.github.io](https://tiennguyentt.github.io/) for case studies and live demos.

### Key results

*Green SM platform results. Some predate my start and are the baseline I build on.*

**Dispatch AI:** 86.88 s to 59.54 s dispatch ETA error, bike; 106.35 s to 71.61 s, car; 11.3% lower actual arrival time in Hanoi and 8.5% lower in Ho Chi Minh City; 26.06% to 22.07% driver cancellations after accept, Hanoi.

**AI services and customers:** 207 ms to 7 ms pickup ETA latency; 40% to 32.5% pickup ETA error (MAPE); 170 to 3K TPS pickup ETA throughput; 6,000 calls a day scored by AI, up to 90% accuracy; 5 to 10 times faster merchant onboarding with AI menu extraction; 16.46% to 12.29% rider cancellation rate, Hanoi.

### Experience

**Green SM** · Lead Product Owner, AI Platforms & Agent Orchestration · Jul 2026 - Present

- Shipped shared AI services (model gateway, RAG and embeddings, decision logs, API contracts) for 7 AI platforms and 7 application teams: pricing, matching, dispatch, fraud, safety, personalization and merchant AI.
- Launched an advisory-first agentic operations platform covering 4 upstream domains, built for millions of trips and orders a day, 30-second signal freshness and 100 ms entity lookup. Every action runs through approved typed tools and needs policy checks and human approval.
- Rolled out an agentic SDLC with 6 agent roles and 4 risk tiers. The top two tiers need human approval.
- Shipped a multi-agent analytics system where 5 specialist agents answer data questions through typed tools instead of raw Text-to-SQL. Agent work is released only after an approval gate and a verification gate pass.
- Ran agent release loops across 4 autonomy stages. Every policy or model change goes through simulation, replay, shadow mode, canary rollout and A/B tests first, and is monitored for drift after launch.
- Launched fail-closed model gateway routing that sends requests by data sensitivity and weighs cost between frontier APIs and self-hosted models. Raw personal data stays on self-hosted models.

**Colonial Surety Company** · Product Engineering · Contract · Feb 2026 - Jul 2026  
Led an emergency PCI payment cutover from Transax to CardPointe across 3 live platforms. Designed 7 insurance products in one application flow.

**Hoookie** · Product Manager · 2023-2026  
Led requirements for a US cross-chain payments network with a 400 ms settlement target. Owned the roadmap for a prediction-market fund run by an autonomous AI agent; a two-month backtest (simulated, not live) returned 137%. Shipped 2 products, aVault and aLink.

**Olmo Technology** · Product Owner · 2022-2023  
Raised bookings 30% by reworking the mobile booking flow and cutting payment time. Led a 12-person Scrum team that launched a livestream app in 6 months and an e-commerce platform in 4 months.

**4/10 Fire Protection Trading Service** · Associate Product Manager · 2019-2022  
Built front-end ERP modules for 6 months, then moved into business analysis, resource management and quality control.

### Selected projects

- **Knowledge Engine** ([code](https://github.com/tiennguyentt/knowledge-engine), [demo](https://tienntt-knowledge-engine.streamlit.app/)). An agent-operated pipeline that turns meeting transcripts into a source-linked wiki. It checks for conflicts, grades specs and requires human sign-off before engineering handoff. It is a synthetic rebuild of a real workflow from my job.
- **Agent plugins** ([code](https://github.com/tiennguyentt/agent-plugins)). Six plugins for Claude Code and Codex, including eval-writer, which turns quality requirements into measurable success criteria and an evaluation design for LLM features.
- **Sport Quant** ([code](https://github.com/tiennguyentt/sport-quant), [demo](https://tienntt-sport-quant.streamlit.app/)). A prediction-market terminal where Elo and Dixon-Coles models score the edge. Deterministic code caps each position at 1%, and the language model cannot override it.

### Skills

**Product management:** 0-to-1 AI products, product strategy, roadmap, prioritization, PRD, BRD, SRS, user stories, acceptance criteria, stakeholder management, cross-functional delivery

**AI platforms and agents:** multi-agent orchestration, agent design, RAG and embeddings, model gateway, AI memory and retrieval, MCP and tool use, API requirements

**AI evaluation and governance:** LLM evaluation (evals), success criteria, release gates, guardrails, human-in-the-loop approval, verification gates, audit logs, simulation and replay, shadow mode, A/B testing, post-launch monitoring, LLM cost and latency tradeoffs

**Fintech and payments:** PCI payment systems, payment gateway migration, wallet, KYC/AML, insurance product flows

**Product tools:** Jira, Confluence, Figma, Notion, Slack, GitHub

**AI prototyping:** Claude Code, Codex, OpenAI API, Whisper, Streamlit, Vercel, prompt and spec design
