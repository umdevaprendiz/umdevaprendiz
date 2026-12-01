<p align="center">
  <img src="name-animado.svg" alt="Sérgio Guilherme" width="100%" style="max-width:700px;" />
</p>

<h3 align="center">Software Engineer · AI / LLM Engineer · LLMOps &amp; Data · Java &amp; Spring Boot · Computer Science Student (UFPB)</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,azure,postgres,mysql,java,spring,kafka,react,vite,ts,js" /><br>
  <img src="https://skillicons.dev/icons?i=html,css,git,githubactions,docker,maven,postman" /><img src="databricks.svg" alt="Databricks" height="48" /><img src="insomnia.svg" alt="Insomnia" height="48" />
</p>

<p align="center">
  <sub>
    <img src="https://cdn.simpleicons.org/gmail/EA4335" width="14" height="14" valign="middle"/> <a href="mailto:sergiodeveloperprofissional27@gmail.com">sergiodeveloperprofissional27@gmail.com</a> ·
    <img src="https://cdn.simpleicons.org/github/9e9e9e" width="14" height="14" valign="middle"/> <a href="https://github.com/umdevaprendiz">github.com/umdevaprendiz</a>
  </sub>
</p>

---

### About me

AI/LLM engineering intern. My day-to-day is keeping production LLM agents (LangChain and LangGraph, on Databricks and Azure) reliable and measurable: I build the benchmarks that show whether an agent got faster, cheaper, or more accurate (latency, tokens per call, accuracy rate), debug the Python pipelines when it didn't, and implement new AI use cases on top of the existing agents, with every experiment tracked in MLflow.

Outside of work, I build AI systems where a wrong answer is costly, and I measure them instead of trusting them. The rule I follow: the LLM reads and writes, anything that must be correct is deterministic, tested code, and "I didn't find it" beats an invented answer. On the software side, I build Java/Spring Boot applications from the schema to the tests, CI, and deployment, and one of them is live with real users: [FinancialBank](https://financialbank.techoverdrive.com.br).

---

### Experience

**AI Analyst / AI Engineer — Intern**
`Python` `LangChain` `LangGraph` `MLflow` `Databricks` `Azure`

- Create and run quality benchmarks for LLM agents: latency, cost per call (tokens), and accuracy rate.
- Administer and maintain production agents built with LangChain and LangGraph, tracked with MLflow.
- Implement AI use cases on the existing agents in Databricks and Azure, tracking experiments with MLflow.
- Ran 7 rounds of reranker benchmarks (98 questions, 25 to 100 candidates) and compared 12 configurations with the official evaluation and paired bootstrap.
- Found that most failures were positions the model left out, and proposed a reading that fills in the omitted positions at the end, which brought invalid answers from agent models at 100 candidates down to zero.
- AI training.
- Endpoint tests.

---

### Live

**[FinancialBank](https://financialbank.techoverdrive.com.br)** — a personal finance app that answers one question: how much of this month's money is left? Expenses, category budgets, recurring bills, and real-time alerts. More than 15 people are using it. 🟢 online · [source code](https://github.com/umdevaprendiz/financialbank)
`Java 25` `Spring Boot` `Spring Security` `Apache Kafka` `MySQL` `Flyway` `React + TypeScript` `Docker` `Coolify` `GitHub Actions`

- Events with Kafka: transactional outbox, idempotent consumers, retries, and a dead letter topic.
- Session stored in the database, CSRF protection, rate limiting, and data export and account deletion (LGPD, Brazil's data protection law).
- Deployed on a VPS with Coolify, HTTPS, and a daily database backup. 100+ tests (JUnit 5, Testcontainers, Vitest).

---

### AI / LLM &amp; data projects

**[FarmaRAG](https://github.com/umdevaprendiz/farma-rag)** — a chat assistant that answers questions about medicines from real package leaflets, always showing its source and refusing when the leaflet doesn't support an answer. It runs locally, with no paid API.
`Python` `LangGraph` `FastAPI` `PostgreSQL + pgvector` `Ollama` `React`

- A 6-node LangGraph agent in which code, not the model, validates citations, numbers, and doses.
- An 80-question benchmark of its own: reranking took the right passage into the first round from 44 to 57 of 70 questions. 435 automated tests.

**[DevOps Agent](https://github.com/umdevaprendiz/agents-DevOps)** — an AI agent that finds failures in containers, logs, and configuration, explains the cause, and proposes the fix as a git branch for you to review. It runs on a local model, so by default nothing leaves your network. 🟡 in progress
`Python` `Ollama` `Docker` `Git` `GitHub Actions`

- No shell tool, 28 deterministic security rules that work as a CI gate, and permission modes in which "no answer" means "no".
- Prompt-injection defense: logs and files are treated as data, and the code refuses any proposed fix that adds a medium or high security finding.
- An evaluation harness with simulated Docker that scores models on 23 scenarios with known causes. 650+ tests, CI on Python 3.10 to 3.13.

**[DataSentinel](https://github.com/umdevaprendiz/data-sentinel-agent)** — an agent that watches business metrics, detects anomalies, investigates the cause, and gives its own opinion. The model proposes and opines; code runs the queries, checks every number, and vetoes any cause it can't confirm.
`Python` `LangGraph` `Ollama` `PostgreSQL + pgvector` `SQLite` `pytest` `GitHub Actions`

- Runs on synthetic data with the cause of each anomaly injected on purpose (20 scenarios), so there is an answer key to measure against.
- Anomaly detector, drill-down, number verifier (every figure in a report comes from a query the code ran), incident memory on pgvector, a LangGraph graph, and an LLM investigator. 305 tests.

**[Java Mind Agent](https://github.com/umdevaprendiz/java-mind-agent)** — a local assistant for Java questions that runs on your own machine with Ollama and picks models according to your hardware. 🟡 in progress
`Java` `Spring Boot 4` `Spring AI` `Ollama` `React + TypeScript` `Maven`

- Agent loop with tools, a detector for the Java version a question is about, a model catalog based on RAM and GPU, SSE streaming, and an OpenAPI contract. 400+ tests.

**[Code Archaeologist](https://github.com/umdevaprendiz/archaeologist-agent)** — a fully local agent, written in Java, that will find the most problematic parts of a legacy Java system by crossing Git history with code complexity, modernize them on separate branches, and prove with tests that behavior did not change. 🟠 early stage: the Git history reader is done; the other agents are not implemented yet.
`Java 21` `Spring Boot 4` `picocli` `Maven` `GitHub Actions`

- Safety limits defined from the start: never touches the main branch, never edits the tests that protect the code, builds run in Docker with no network. An audit log and tests that fail the build if credentials leak. 192 tests, CI on Linux, Windows and macOS.

**[Juris.IA](https://github.com/umdevaprendiz/Juris.IA)** — a tool for law students: describe a criminal case and the agent finds the crime and suggests circumstances, citing the article and the phrase from the case behind each one. The sentence itself is always calculated by deterministic code, step by step. The agent is rule-based (legal lexicon and BM25), with no LLM.
`Python` `FastAPI` `Docker` `GitHub Actions` `Playwright`

- 5,271 indexed articles and 316 offense types. Evaluated on 130 case descriptions, 46 search questions (89.1% right at first position), and 17 hand-computed sentencing cases.

**[churn-prediction-ml](https://github.com/umdevaprendiz/churn-prediction-ml)** — a model that predicts which customers are likely to cancel and turns it into decisions: tuned decision threshold, customer personas, what-if scenarios, and campaign ROI, with an API and a Power BI dashboard. Built on a synthetic dataset.
`Python` `pandas` `scikit-learn` `FastAPI` `Power BI`

- Three models compared (ROC-AUC 0.80); moving the decision threshold raised recall from 56% to 74%.

---

### Other software engineering projects

**[AppStudying](https://github.com/umdevaprendiz/AppStudying)** — a study platform where students organize subjects, track study time, connect with study partners, join groups, and chat in real time. 159 automated tests and CI.
`Spring Boot` `React` `MySQL` `Docker` `WebSocket`

**[Gestão de Bebidas](https://github.com/umdevaprendiz/gestao-de-bebidas)** — a console system for a drink store's stock and sales, built in plain Java by a group of three for a university course: object-oriented design, custom exceptions, and CSV persistence. 34 JUnit 5 tests.
`Java 17` `Maven` `JUnit 5`

---

### Education &amp; languages

Computer Science — UFPB *(expected graduation: 2030)* · Networking Technician — ETEMERB
Portuguese (native) · English (B2) · Spanish (basic/intermediate)
