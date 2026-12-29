# Nagam Naidu

**Engineering Manager, Quality Engineering**
Agentic QA · LLM Evaluation · Test Automation Architecture

Pune, India · [LinkedIn](https://www.linkedin.com/in/nagamnaidu/) · [Medium](https://medium.com/@jdnaidu15)

---

## About

I lead a quality engineering team that works across several product squads. My work sits where test automation meets AI. I design systems that check whether LLM agents, MCP servers and AI-driven products behave correctly, and I build the platforms that let a QA function scale.

The central problem I work on is the test oracle for non-deterministic systems. Traditional automation assumes that the same input always gives the same output. AI systems break that assumption. My approach is to establish correctness by triangulating several independent signals: deterministic checks, LLM-as-judge evaluation, comparison against ground-truth data, trace analysis, and targeted human review. I've formalised this as the **Truth Stack**, a five-layer framework for agentic QA.

> Evaluation is QA for AI.

---

## Focus Areas

| Area | Scope |
|---|---|
| Agentic QA | Agent-driven planning, execution and triage of end-to-end validations |
| LLM Evaluation | Metric-based scoring of correctness, grounding, hallucination and task completion |
| LLM Observability | Tracing and run analysis in LangSmith, Langfuse and Braintrust |
| MCP Testing | Functional, security and load testing of Model Context Protocol servers |
| QA Platforms | Automation as a service, test sharding, quality intelligence dashboards |

---

## Agentic Validation Pipeline

| Stage | Description |
|---|---|
| 1. Plan | A planner agent turns requirements into test scenarios |
| 2. Execute | Executor agents run scenarios across UI (Playwright), API and MCP tool layers |
| 3. Evaluate | DeepEval metrics combined with deterministic assertions |
| 4. Trace | Each run is captured in LangSmith, Langfuse and Braintrust for root-cause analysis |
| 5. Report | Results flow into the QA intelligence dashboard |
| 6. Gate | A CI quality gate decides whether to release or triage |

---

## Selected Work

### Agentic Framework for End-to-End Validation
- **Problem:** Hand-written end-to-end tests can't keep up with AI features that change often, and fixed assertions can't judge free-text output.
- **Approach:** AI agents plan and run scenarios across UI, API and MCP layers. DeepEval scores the outputs, and every run is fully traced.
- **Outcome:** Validation now checks whether answers are correct, grounded and safe, not just whether the interface behaves.

### MCP Server Testing
- **Problem:** Agent reliability depends on the tools it calls. Picking the wrong tool, or getting subtly wrong data back, leads to confident but wrong answers.
- **Approach:** Functional, security and load testing that checks tool selection, response correctness and data accuracy against the source of truth.
- **Outcome:** Vulnerabilities and data defects are found before they reach users.

### QA Intelligence Dashboard
- **Problem:** Quality signals were spread across Jira, test runs and spreadsheets.
- **Approach:** A live dashboard that brings together test results, defects and team capacity. Built with FastAPI, React and PostgreSQL, and integrated with Jira.
- **Outcome:** One shared, data-backed view for quality reviews and capacity planning.

### Automation as a Service and Test Sharding
- **Problem:** Teams set up and ran automation inconsistently, and suites kept getting slower.
- **Approach:** A central automation service that teams trigger on demand or from CI. Test sharding spreads suites across parallel runners.
- **Outcome:** Automation became a shared platform, and execution time stays flat as coverage grows.

---

## Earlier Work: Automation at Scale

| Project | Summary |
|---|---|
| Kubernetes migration of an API test suite | Cut execution time from ~15 minutes to ~2 minutes, with autoscaling based on demand |
| Selenium Grid on Kubernetes | Dynamic node scaling for parallel execution across clusters, with better fault tolerance |
| Auto-scaling Selenium Grid on AWS | Large-scale parallel execution that cut suite run times sharply |
| Continuous performance testing in CI/CD | Jenkins pipelines with Grafana dashboards that catch performance regressions during development |
| Data validation pipelines | Checks for data integrity and accuracy across complex systems |
| Real-time data replay framework | Replays production-like data scenarios to prove reliability before release |
| Test automation frameworks | Pytest (unit and integration), Playwright (cross-browser), Puppeteer (UI performance), JMeter (API load) |
| Containerised test environments | Docker-based environments for reproducible builds |

---

## Technical Skills

| Category | Tools |
|---|---|
| AI Evaluation and Observability | DeepEval, LangSmith, Langfuse, Braintrust, MCP, Ollama, Claude, OpenAI |
| Test Automation | Python, Pytest, Playwright, Selenium, Puppeteer, JMeter |
| Platform and Infrastructure | Docker, Kubernetes, AWS, Jenkins |
| Data and Visualisation | FastAPI, React, PostgreSQL, Grafana, Apache Superset |

---

## Talks and Writing

- **AI Model Lab: A Unified Platform for AI Model Exploration and Evaluation.** BrowserStack Meetup, Pune, 2026
- **The Truth Stack:** a triangulation-based framework for agentic QA
- **QA Intelligence with Apache Superset**

More articles on [Medium](https://medium.com/@jdnaidu15).

---

## Contact

Open to conversations on AI evaluation, agentic QA and building quality engineering platforms.
[LinkedIn](https://www.linkedin.com/in/nagamnaidu/) · [Medium](https://medium.com/@jdnaidu15)
