<h1 align="center">Hi, I'm Nagam Naidu 👋</h1>

<h3 align="center">Engineering Manager, QA · Agentic QA & AI Evaluation · Automation Architect</h3>

<p align="center">
  <i>I help teams ship AI products they can actually trust.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nagamnaidu/"><img src="https://img.shields.io/badge/LinkedIn-nagamnaidu-0A66C2?style=for-the-badge&logo=linkedin" /></a>
  <a href="https://medium.com/@YOUR_HANDLE"><img src="https://img.shields.io/badge/Medium-Read%20my%20articles-000000?style=for-the-badge&logo=medium" /></a>
  <img src="https://img.shields.io/badge/📍-Pune,%20India-555555?style=for-the-badge" />
</p>

***
⚡ TL;DR

🧪 I test things that don't give the same answer twice: LLM agents, MCP servers and AI-powered products.
🤖 I build agentic QA: agents that plan, run and judge end-to-end validations, scored by DeepEval and traced in LangSmith, Langfuse and Braintrust.
🏗️ I've spent years on automation at scale: Selenium Grid on Kubernetes, test sharding, automation as a service and performance gates in CI/CD.
👥 I lead a QA team that works across several product squads, and I care as much about how the team works as about the tools it uses.

***
🎯 The problem I'm obsessed with

Traditional test automation rests on one assumption: same input → same output → assert equals.

AI breaks that assumption. Ask an agent the same question twice and you might get two different answers, both correct, or one quietly wrong. The agent might also call the wrong tool, use stale data, or produce text that sounds right and isn't.

So the question I keep coming back to is this:

> How do you build a test oracle for a system that's allowed to be creative?

My answer is to stop relying on a single assertion and triangulate truth from several independent signals. Those signals are deterministic checks, LLM-as-judge evaluation, ground-truth data comparison, trace inspection and human review where it matters. I've written this approach up as the Truth Stack, a five-layer framework for agentic QA.

> 💡 Evaluation is QA for AI. The discipline that made test automation trustworthy, meaning oracles, baselines, regression suites and CI gates, now has to apply to systems that don't behave the same way every time.

***
🧭 How an agentic QA run works

flowchart LR
    A[📋 Requirement / user story] --> B[🧠 Planner agent<br/>designs test scenarios]
    B --> C[⚙️ Executor agents]
    C --> C1[🌐 UI · Playwright]
    C --> C2[🔌 API]
    C --> C3[🧩 MCP tools]
    C1 & C2 & C3 --> D[⚖️ Evaluation<br/>DeepEval metrics + deterministic checks]
    D --> E[🔍 Tracing<br/>LangSmith · Langfuse · Braintrust]
    E --> F[📊 QA intelligence dashboard]
    F --> G{🚦 CI quality gate}
    G -->|pass| H[✅ Ship]
    G -->|fail| I[🐞 Triage with full trace]

***
🚀 Featured work

🤖 Agentic framework for end-to-end validation
The problem: Writing and maintaining end-to-end tests for AI features by hand doesn't scale. The features change weekly, and plain assertions can't judge free-text output.
What I built: A framework where AI agents plan scenarios, run them across UI, API and MCP layers, and hand the results to DeepEval for scoring on relevance, faithfulness, hallucination and task completion. Every run is traced in LangSmith, Langfuse and Braintrust, so a failure arrives with the full reasoning chain attached, not just a red tick.
Why it matters: QA moves from "did the button work?" to "was the answer right, grounded and safe?"

🧩 MCP server testing
The problem: MCP servers are how agents reach real tools and data. If the agent picks the wrong tool, or the tool returns slightly wrong data, the whole answer is wrong, even when it sounds confident.
What I built: Functional, security and performance/load testing for Model Context Protocol servers. It checks that the agent chooses the right tool, that responses are correct, and that the data returned matches the source of truth. Security probes look for vulnerabilities before users find them.
Why it matters: An agent is only as trustworthy as the tools it calls.

📊 QA intelligence dashboard
The problem: Quality data was spread across Jira, test runs and spreadsheets, so nobody had one honest answer to "how are we doing?"
What I built: A live dashboard that brings test results, defects and team capacity into a single view (FastAPI · React · PostgreSQL, integrated with Jira).
Why it matters: Conversations about quality stop being about opinions and start being about data. Capacity planning gets easier too.

⚙️ Automation as a service + test sharding
The problem: Each team ran automation its own way, with its own setup, and suites kept getting slower.
What I built: A central automation service that any team can trigger on demand or from CI. Behind it, test sharding splits suites across parallel runners so wall-clock time stays low as coverage grows.
Why it matters: Automation becomes a shared platform instead of a script someone has to babysit.

***
🛤️ My journey: from frameworks to agents

<table>
<tr>
<td width="25%" valign="top">

1️⃣ Build
Getting automation right

Pytest framework for unit and integration tests
Playwright cross-browser automation
Puppeteer UI performance benchmarking
JMeter API load and performance testing
Dockerized, reproducible test environments

</td>
<td width="25%" valign="top">

2️⃣ Scale
Making it fast and parallel

Auto-scaling Selenium Grid on AWS
Selenium Grid moved to Kubernetes with dynamic node scaling
Kubernetes test execution across clusters
Test sharding across parallel runners
Automation as a service

</td>
<td width="25%" valign="top">

3️⃣ Observe
Making quality visible

Continuous performance testing in CI/CD (Jenkins)
Real-time Grafana dashboards
Data validation pipelines
Real-time data replay framework
QA intelligence dashboard

</td>
<td width="25%" valign="top">

4️⃣ Intelligence
Testing AI, with AI

Agentic end-to-end validation framework
LLM evaluation with DeepEval
Tracing in LangSmith, Langfuse and Braintrust
MCP server testing
System prompt diff and adversarial testing

</td>
</tr>
</table>

***
🏆 Wins I'm proud of

	Result
⚡ API test suite → Kubernetes	Execution cut from ~15 min to ~2 min, with autoscaling based on demand
🌐 Selenium Grid → Kubernetes	Nodes scale with the workload, so parallel runs got faster and more fault-tolerant across clusters
📈 Performance testing in CI/CD	Performance regressions are caught during development, not after release, with live Grafana KPIs
🔁 Data replay framework	Production-like data scenarios are replayed safely to prove reliability before go-live
🤖 Agentic QA in practice	AI features are validated on answer quality, grounding and tool use, not just on UI behavior
	***
🛠️ Toolbox

🧠 AI evaluation & observability
![DeepEval](https://img.shields.io/badge/-DeepEval-333333?style=flat)![LangSmith](https://img.shields.io/badge/-LangSmith-333333?style=flat&logo=langchain)![Langfuse](https://img.shields.io/badge/-Langfuse-333333?style=flat)![Braintrust](https://img.shields.io/badge/-Braintrust-333333?style=flat)![MCP](https://img.shields.io/badge/-MCP-333333?style=flat)![Ollama](https://img.shields.io/badge/-Ollama-333333?style=flat&logo=ollama)![Claude](https://img.shields.io/badge/-Claude-333333?style=flat&logo=anthropic)![OpenAI](https://img.shields.io/badge/-OpenAI-333333?style=flat&logo=openai)
🧪 Automation & performance
![Python](https://img.shields.io/badge/-Python-333333?style=flat&logo=python)![Pytest](https://img.shields.io/badge/-Pytest-333333?style=flat&logo=pytest)![Playwright](https://img.shields.io/badge/-Playwright-333333?style=flat&logo=playwright)![Selenium](https://img.shields.io/badge/-Selenium-333333?style=flat&logo=selenium)![Puppeteer](https://img.shields.io/badge/-Puppeteer-333333?style=flat&logo=puppeteer)![JMeter](https://img.shields.io/badge/-JMeter-333333?style=flat&logo=apachejmeter)
☁️ Platform & data
![Docker](https://img.shields.io/badge/-Docker-333333?style=flat&logo=docker)![Kubernetes](https://img.shields.io/badge/-Kubernetes-333333?style=flat&logo=kubernetes)![AWS](https://img.shields.io/badge/-AWS-333333?style=flat&logo=amazon-aws)![Jenkins](https://img.shields.io/badge/-Jenkins-333333?style=flat&logo=jenkins)![Grafana](https://img.shields.io/badge/-Grafana-333333?style=flat&logo=grafana)![FastAPI](https://img.shields.io/badge/-FastAPI-333333?style=flat&logo=fastapi)![React](https://img.shields.io/badge/-React-333333?style=flat&logo=react)![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-333333?style=flat&logo=postgresql)![Apache Superset](https://img.shields.io/badge/-Superset-333333?style=flat&logo=apache)
***
👥 How I lead

Quality is a team sport. QA engineers sit inside product squads, not at the end of a pipeline.
Platforms over heroics. If a task is done twice, it becomes a service, a dashboard or an agent.
Data over opinions. Capacity, coverage and defect trends are visible to everyone, all the time.
Learn in public. The team experiments with new AI tooling early and shares what works.

***
✍️ Writing & talks

🎤 AI Model Lab: a unified platform for AI model exploration and evaluation. BrowserStack Meetup, Pune (2026). It takes beginners from LLM basics to evaluation with DeepEval, MCP and local models on Ollama. 
📝 The Truth Stack: a five-layer, triangulation-based framework for agentic QA
📝 QA intelligence with open-source BI (Apache Superset)
📝 System prompt testing: catching regressions with diff analysis and adversarial testing

👉 More on Medium and LinkedIn

***
🤝 Let's talk if you're…

figuring out how to test an LLM agent or MCP server
choosing between evaluation and observability tools (DeepEval, LangSmith, Langfuse, Braintrust)
scaling a QA team or turning test automation into a platform

<p align="center">
  <a href="https://www.linkedin.com/in/nagamnaidu/"><img src="https://img.shields.io/badge/Say%20hi%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin" /></a>
</p>

<p align="center"><i>"Evaluation is QA for AI."</i></p>
