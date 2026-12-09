<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&lines=Building+observable+AI+agent+runtimes;Java+17+%2B+Spring+Boot+3.5+%2B+Spring+Cloud+Gateway;Zero-dependency+Python+cores%2C+with+tests;Every+claim+backed+by+reproducible+numbers" alt="typing" />

# Hi, I'm zhoubiao188 👋

**AI agent infrastructure in Java & Python — observable, auditable, testable.**

Shanghai, China · 75 public repositories

[![Followers](https://img.shields.io/github/followers/zhoubiao188?label=Followers&style=social)](https://github.com/zhoubiao188?tab=followers)
[![Stars](https://img.shields.io/github/stars/zhoubiao188?label=Total%20Stars&style=social)](https://github.com/zhoubiao188?tab=repositories&sort=stargazers)

</div>

---

### 🧭 About me

- 🔭 Currently building **agent runtimes, guardrails and evals** — typed tools, budgets, tracing, human-in-the-loop approval.
- ☕ Java 17 · Spring Boot 3.5 · Spring Cloud Gateway · Vue 3 / React 19
- 🐍 Python cores with **zero runtime dependencies** — if it can't be tested, it doesn't ship.
- 📊 I like reproducible benchmarks: every repo carries before/after numbers and a test count.
- ☁️ Hands-on **火山引擎 (Volcano Engine)** series: API Gateway, CDN, Live, VOD, SLB/ALB, Kafka, MySQL, ECS.
- 📍 Shanghai, China

### 🛠 Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### 📊 GitHub

<div align="center">

<img height="150" src="https://streak-stats.demolab.com?user=zhoubiao188&theme=github-dark&hide_border=true" alt="streak" />

<img height="150" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=zhoubiao188&theme=github_dark" alt="repos per language" />
<img height="150" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=zhoubiao188&theme=github_dark&utcOffset=8" alt="productive time" />

</div>

### 🚀 Featured projects

| Project | What it is | Proof |
| :-- | :-- | :-- |
| **[agent-genui](https://github.com/zhoubiao188/agent-genui)** | Generative UI for AI agents: typed SSE protocol, allowlisted component contracts, Vue 3 / React 18 renderers | Protocol + 2 renderers |
| **[agent-injection-guard](https://github.com/zhoubiao188/agent-injection-guard)** | Indirect prompt-injection defense for tool-using agents: taint tracking, tool policy, human approval | **8/8 attacks blocked**, 0 false positives |
| **[querypilot](https://github.com/zhoubiao188/querypilot)** | Read-only Text-to-SQL agent with AST guardrails, auto-repair, PII masking and full audit trail | AST guard + audit |
| **[agent-eval-gate](https://github.com/zhoubiao188/agent-eval-gate)** | Agent regression eval & release gate: trajectory assertions, pass@k, McNemar, LLM-judge calibration | **98 tests**, zero deps |
| **[agentlens](https://github.com/zhoubiao188/agentlens)** | Trace layer that answers "which step went wrong first": deviation, propagation, tail sampling, OTLP | **187 tests**, zero deps |
| **[llm-semantic-router](https://github.com/zhoubiao188/llm-semantic-router)** | Cost optimization: semantic cache + tiered model routing + JSON upgrade + budget guard | **−92.7% cost**, 44 tests |
| **[surejson](https://github.com/zhoubiao188/surejson)** | Turns "almost JSON" from LLMs into schema-valid data, with a full repair trail | **268 tests**, zero deps |
| **[agent-resume](https://github.com/zhoubiao188/agent-resume)** | Crash-safe agent runtime: step journal, fencing lease, idempotent tools, resumable SSE | Resumable SSE |

<sub>…and 60+ more in [repositories](https://github.com/zhoubiao188?tab=repositories).</sub>

### ☁️ 火山引擎 practice series

Real numbers, reproducible experiments, Java end to end:

- **[volc-apigw-shield](https://github.com/zhoubiao188/volc-apigw-shield)** — timeout / retry / circuit breaker / rate limit: **25 QPS → 7,208 QPS**
- **[volc-live-firstframe](https://github.com/zhoubiao188/volc-live-firstframe)** — live first frame **18.5s → 0.35s**
- **[volc-live-low-latency-java-demo](https://github.com/zhoubiao188/volc-live-low-latency-java-demo)** — HLS **10.04s** vs HTTP-FLV **1.55s**
- **[volc-mysql-slow-sql](https://github.com/zhoubiao188/volc-mysql-slow-sql)** — one low-selectivity index: 1.1s → **3.2s**; composite index → **1.6ms**
- **[volc-kafka-order-peak](https://github.com/zhoubiao188/volc-kafka-order-peak)** — peak shaving: **252 → 8,810 QPS**
- **[volc-alb-canary-java-demo](https://github.com/zhoubiao188/volc-alb-canary-java-demo)** — 10% canary cuts 5% failure to **0.414%**, second-level rollback

### 📫 Reach me

- GitHub: [@zhoubiao188](https://github.com/zhoubiao188)
- Issues and discussions are welcome — the repos with tests are the ones I maintain most actively.

<div align="center">
<sub>⭐ If any of these helped you, a star is the best thanks.</sub>
</div>
