# CodeGuard Ops (Incident Platform) — Code Intelligence, Live Monitoring & AI Root-Cause Analysis

**Live App:** [https://codeguard-ops.duckdns.org](https://codeguard-ops.duckdns.org)  
**Author:** Priyambad Dubey ([priyambaddubey2004@gmail.com](mailto:priyambaddubey2004@gmail.com))

CodeGuard Ops is an open-source, multi-tenant reliability and code-security platform. Think of it as combining **automated security and code scanning** (like Snyk or SonarQube) with **live application monitoring and AI incident investigation** (like Datadog + an AI on-call engineer) in a single dashboard.

> **Core Design Principle:** Deployments, commits, and AI hypotheses are **evidence-cited suggestions, not blind proofs**. Every security finding and statistical incident is detected deterministically first; Gemini AI is used strictly to explain root causes and code fixes using cited evidence. Any sample/demo items are clearly labeled `DEMO` and never mixed with real workspace data.

---

## What This Project Does (In Simple Words)

1. **Scans Your Code Before & After Deployment:** Connects to your GitHub repositories and runs deterministic static-analysis and security scanners (Semgrep, Bandit, Ruff, ESLint, TypeScript `tsc`, Gitleaks, and dependency audits) to catch hardcoded secrets, SQL/NoSQL injections, unsafe patterns, and type errors.
2. **Monitors Your Live Node.js / Express Apps:** Uses a lightweight OpenTelemetry SDK (`@incident-platform/node`) to stream live HTTP request latencies, error rates, traces, and logs to your workspace.
3. **Detects Outages & Spikes Automatically:** Watches live traffic for statistical anomalies (z-score spikes in error rates or p95 latency) and groups related signals into a single actionable incident.
4. **Explains *Why* Something Broke (AI RCA):** Uses Gemini (`gemini-3.5-flash-lite` / `gemini-2.5-flash`) to cross-reference live error traces with recent deployments and code findings, generating a ranked, human-reviewable Root-Cause Analysis (RCA).

---

## What You Will Find Inside the Live Dashboard

Visit **[https://codeguard-ops.duckdns.org](https://codeguard-ops.duckdns.org)** and create a free account (each user automatically gets an isolated workspace where they are the workspace `owner`). Here is what each section in the sidebar does:

| Dashboard Section | What You Will Find & How to Read It |
| :--- | :--- |
| **Overview** | Your command center: total connected repositories, active applications, open incidents, and recent security findings at a glance. |
| **Repositories** | All GitHub repos linked to your workspace. Click any repository to trigger a fresh scan, inspect its health score, and view file-level issues. |
| **Code (Findings Explorer)** | Every security vulnerability, leaked secret, or code smell found across your repos—filterable by severity (`Critical`, `High`, `Medium`, `Low`), scanner tool, and status. Clicking a finding shows the exact file path, line number, code snippet, and an AI-assisted fix explanation. |
| **Applications** | Your live running services (e.g., an Express/MERN backend). Creating an application generates a **one-time API ingestion key** (`ip_live_...`) used by the SDK to send telemetry, plus live charts for Request Rate, Error Rate, and p95 Latency. |
| **Incidents** | Real-time feed of detected anomalies and outages. Clicking an incident opens the **Incident Investigation View**, showing the timeline, affected endpoints, raw evidence logs/metrics, and ranked **AI Root-Cause Hypotheses** that you can confirm, resolve, or dismiss. |
| **Deployments** | Tracks release versions and commit SHAs for your applications so spikes in errors or latency can be correlated with a recent code push. |
| **Integrations** | Shows the connection status of GitHub, AI Reasoning (Gemini), and alerting channels (Slack / PagerDuty). Unconfigured optional integrations explicitly show `Not configured`. |
| **Reports** | High-level reliability and security posture summaries across your workspace repositories and services. |
| **Settings** | Manage your workspace profile, team members & RBAC roles (`owner`, `admin`, `developer`, `viewer`), and API ingestion key rotation. |

---

## Step-by-Step: How to Connect Your GitHub Repo & Run Your First Scan

1. **Sign Up & Open Your Workspace:**
   Go to **[https://codeguard-ops.duckdns.org/signup](https://codeguard-ops.duckdns.org/signup)**, register with your email and password, and log in.
2. **Connect GitHub:**
   Navigate to **Integrations** (or **Repositories → Connect Repository**) in the left sidebar and authorize the GitHub App for the repositories you want to monitor.
3. **Trigger a Code & Security Scan:**
   Open **Repositories**, select your repository, and click **Scan Now**. The background worker clones the target branch in an isolated sandbox and runs the configured security/quality scanners.
4. **Inspect & Triage Findings:**
   Go to **Code** (or click into the repository) to review detected issues:
   - **Severity badges** (`Critical` / `High` / `Medium` / `Low`) tell you what to fix first (e.g., leaked API keys or injection risks).
   - **Rule ID & File Location** point directly to the offending line in your repository.
   - **AI Explanation** translates scanner rules into plain English and suggests how to patch the code safely.

---

## Step-by-Step: Monitor a Live Node.js / Express App

1. In the dashboard, go to **Applications → New Application**, give your service a name (e.g., `apna-swad-backend`), and copy the generated **`INGESTION_KEY`** (shown once).
2. Install the OpenTelemetry SDK in your Node.js project (`packages/node-sdk` in this repo; see `docs/guides/nodejs-onboarding.md` for full options):
   ```js
   // Initialize at the very top of your entrypoint (before importing express)
   const { initTelemetry } = require("@incident-platform/node");

   initTelemetry({
     endpoint: "[https://codeguard-ops.duckdns.org/ingest](https://codeguard-ops.duckdns.org/ingest)",
     apiKey: process.env.INCIDENT_INGESTION_KEY,
     serviceName: "apna-swad-backend",
     environment: "production",
   });

   ```markdown
# CodeGuard Ops (Incident Platform) — Code Intelligence, Live Monitoring & AI Root-Cause Analysis

**Live App:** [https://codeguard-ops.duckdns.org](https://codeguard-ops.duckdns.org)  
**Author:** Priyambad Dubey ([priyambaddubey2004@gmail.com](mailto:priyambaddubey2004@gmail.com))

CodeGuard Ops is an open-source, multi-tenant reliability and code-security platform. Think of it as combining **automated security and code scanning** (like Snyk or SonarQube) with **live application monitoring and AI incident investigation** (like Datadog + an AI on-call engineer) in a single dashboard.

> **Core Design Principle:** Deployments, commits, and AI hypotheses are **evidence-cited suggestions, not blind proofs**. Every security finding and statistical incident is detected deterministically first; Gemini AI is used strictly to explain root causes and code fixes using cited evidence. Any sample/demo items are clearly labeled `DEMO` and never mixed with real workspace data.

---

## What This Project Does (In Simple Words)

1. **Scans Your Code Before & After Deployment:** Connects to your GitHub repositories and runs deterministic static-analysis and security scanners (Semgrep, Bandit, Ruff, ESLint, TypeScript `tsc`, Gitleaks, and dependency audits) to catch hardcoded secrets, SQL/NoSQL injections, unsafe patterns, and type errors.
2. **Monitors Your Live Node.js / Express Apps:** Uses a lightweight OpenTelemetry SDK (`@incident-platform/node`) to stream live HTTP request latencies, error rates, traces, and logs to your workspace.
3. **Detects Outages & Spikes Automatically:** Watches live traffic for statistical anomalies (z-score spikes in error rates or p95 latency) and groups related signals into a single actionable incident.
4. **Explains *Why* Something Broke (AI RCA):** Uses Gemini (`gemini-3.5-flash-lite` / `gemini-2.5-flash`) to cross-reference live error traces with recent deployments and code findings, generating a ranked, human-reviewable Root-Cause Analysis (RCA).

---

## What You Will Find Inside the Live Dashboard

Visit **[https://codeguard-ops.duckdns.org](https://codeguard-ops.duckdns.org)** and create a free account (each user automatically gets an isolated workspace where they are the workspace `owner`). Here is what each section in the sidebar does:

| Dashboard Section | What You Will Find & How to Read It |
| :--- | :--- |
| **Overview** | Your command center: total connected repositories, active applications, open incidents, and recent security findings at a glance. |
| **Repositories** | All GitHub repos linked to your workspace. Click any repository to trigger a fresh scan, inspect its health score, and view file-level issues. |
| **Code (Findings Explorer)** | Every security vulnerability, leaked secret, or code smell found across your repos—filterable by severity (`Critical`, `High`, `Medium`, `Low`), scanner tool, and status. Clicking a finding shows the exact file path, line number, code snippet, and an AI-assisted fix explanation. |
| **Applications** | Your live running services (e.g., an Express/MERN backend). Creating an application generates a **one-time API ingestion key** (`ip_live_...`) used by the SDK to send telemetry, plus live charts for Request Rate, Error Rate, and p95 Latency. |
| **Incidents** | Real-time feed of detected anomalies and outages. Clicking an incident opens the **Incident Investigation View**, showing the timeline, affected endpoints, raw evidence logs/metrics, and ranked **AI Root-Cause Hypotheses** that you can confirm, resolve, or dismiss. |
| **Deployments** | Tracks release versions and commit SHAs for your applications so spikes in errors or latency can be correlated with a recent code push. |
| **Integrations** | Shows the connection status of GitHub, AI Reasoning (Gemini), and alerting channels (Slack / PagerDuty). Unconfigured optional integrations explicitly show `Not configured`. |
| **Reports** | High-level reliability and security posture summaries across your workspace repositories and services. |
| **Settings** | Manage your workspace profile, team members & RBAC roles (`owner`, `admin`, `developer`, `viewer`), and API ingestion key rotation. |

---

## Step-by-Step: How to Connect Your GitHub Repo & Run Your First Scan

1. **Sign Up & Open Your Workspace:**
   Go to **[https://codeguard-ops.duckdns.org/signup](https://codeguard-ops.duckdns.org/signup)**, register with your email and password, and log in.
2. **Connect GitHub:**
   Navigate to **Integrations** (or **Repositories → Connect Repository**) in the left sidebar and authorize the GitHub App for the repositories you want to monitor.
3. **Trigger a Code & Security Scan:**
   Open **Repositories**, select your repository, and click **Scan Now**. The background worker clones the target branch in an isolated sandbox and runs the configured security/quality scanners.
4. **Inspect & Triage Findings:**
   Go to **Code** (or click into the repository) to review detected issues:
   - **Severity badges** (`Critical` / `High` / `Medium` / `Low`) tell you what to fix first (e.g., leaked API keys or injection risks).
   - **Rule ID & File Location** point directly to the offending line in your repository.
   - **AI Explanation** translates scanner rules into plain English and suggests how to patch the code safely.

---

## Step-by-Step: Monitor a Live Node.js / Express App

1. In the dashboard, go to **Applications → New Application**, give your service a name (e.g., `apna-swad-backend`), and copy the generated **`INGESTION_KEY`** (shown once).
2. Install the OpenTelemetry SDK in your Node.js project (`packages/node-sdk` in this repo; see `docs/guides/nodejs-onboarding.md` for full options):
   ```js
   // Initialize at the very top of your entrypoint (before importing express)
   const { initTelemetry } = require("@incident-platform/node");

   initTelemetry({
     endpoint: "[https://codeguard-ops.duckdns.org/ingest](https://codeguard-ops.duckdns.org/ingest)",
     apiKey: process.env.INCIDENT_INGESTION_KEY,
     serviceName: "apna-swad-backend",
     environment: "production",
   });

```

3. Restart your Node.js server. Live HTTP latency, status codes, traces, and errors will immediately appear under **Applications**, and any sudden error/latency spike will automatically create an incident under **Incidents** with Gemini root-cause analysis.

---

## System Architecture & Current Deployment Status

The live deployment at **[https://codeguard-ops.duckdns.org](https://codeguard-ops.duckdns.org)** runs on an Azure Linux VM via Docker Compose behind Caddy automatic HTTPS:

| Component | Stack & Role | Status |
| --- | --- | --- |
| **Dashboard (`apps/dashboard`)** | Next.js (App Router, TypeScript, Tailwind) multi-tenant web UI | Live in production |
| **API Gateway (`apps/api-gateway`)** | FastAPI REST API, RBAC auth, GitHub webhooks & background scan worker | Live in production |
| **Ingestion Service (`apps/ingestion-service`)** | High-throughput OTLP/HTTP JSON receiver for metrics, logs, and traces | Live in production |
| **Correlation Engine (`apps/correlation-engine`)** | Statistical anomaly detector (z-score on error rate & p95 latency) | Live in production |
| **Reasoning Service (`apps/reasoning-service`)** | Evidence-grounded RCA & code explanation pipeline powered by Gemini | Live in production |
| **Storage & Event Bus (`infra/docker`)** | PostgreSQL (tenants, repos, findings, incidents), ClickHouse (telemetry), Redpanda/Kafka | Live in production |
| **Scanners (`packages/scanner`)** | Semgrep, Bandit, Ruff, ESLint, `tsc`, Gitleaks, dependency audit parsers | Active |
| **Slack / PagerDuty Alerts (`apps/alert-router`)** | Outbound webhook & paging integrations (optional per workspace) | Code tested; optional credentials |

---

## Running Locally (Self-Hosted)

```bash
git clone [https://github.com/priyam-dubey/incident-platform-final.git](https://github.com/priyam-dubey/incident-platform-final.git)
cd incident-platform-final
cp .env.example .env                       # Configure Postgres, ClickHouse, JWT secret, and LLM_API_KEY
make infra-up && make migrate              # Start Postgres, ClickHouse, Redpanda, and microservices
open http://localhost:3000                 # Create an account → add a repo or application

```

### Automated Test Suite

```bash
make test-all          # Python packages and microservices
make test-gateway      # API gateway integration tests on PostgreSQL
make test-scanner      # Deterministic security/quality scanner suite
make test-node-sdk     # OpenTelemetry Node.js SDK tests
make test-e2e          # End-to-end telemetry ingestion & incident pipeline
make test-ui-e2e       # Playwright browser end-to-end checks

```

---

## Repository Structure & Documentation

```text
├── apps/
│   ├── api-gateway/          # FastAPI core API, auth/RBAC, GitHub integration & scan worker
│   ├── dashboard/            # Next.js web application
│   ├── ingestion-service/    # OTLP/HTTP JSON telemetry ingestion service
│   ├── correlation-engine/   # Statistical incident detection service
│   ├── reasoning-service/    # Gemini evidence-cited RCA & code explanation worker
│   └── alert-router/         # Incident notification routing
├── packages/
│   ├── db/                   # PostgreSQL & ClickHouse schemas and migrations
│   ├── schemas/              # Shared Pydantic domain models
│   ├── redaction/            # Secret & PII scrubbing before storage/LLM calls
│   ├── llm/                  # Provider-agnostic Gemini/LLM client with strict citation validation
│   ├── scanner/              # Unified runner for Semgrep, Bandit, Ruff, ESLint, tsc, Gitleaks
│   └── node-sdk/             # OpenTelemetry auto-instrumentation SDK for Node.js/Express
├── infra/docker/             # Production & local Docker Compose manifests and Caddy config
├── docs/                     # Architecture, API reference, deployment & onboarding guides
└── tests/                    # Unit, integration, e2e, and Playwright UI test suites

```

* **Architecture Deep Dive:** `docs/architecture.md`
* **REST & Ingestion API Reference:** `docs/api.md`
* **Deployment Guide:** `docs/deployment.md`
* **Guides:** `docs/guides/nodejs-onboarding.md` · `docs/guides/github-app-setup.md` · `docs/guides/gemini-setup.md`

---

## Known Limitations

* **Email Delivery:** SMTP/transactional email is not configured on the free-tier demo instance (password-reset tokens are generated in the database rather than emailed).
* **Telemetry Protocol:** Ingestion accepts OTLP/HTTP **JSON** (Protobuf is not enabled); Node.js auto-instrumentation covers `http`, `express`, and `mongodb`.
* **Statistical Detection Floors:** Low-traffic apps require minimum request volume before anomaly z-scores trigger an incident so low-traffic noise doesn't cause false alarms.

## Contributing & License

Contributions are welcome—fork the repository, create a feature branch with tests, and open a pull request. Open-source project maintained by **Priyambad Dubey** ([priyambaddubey2004@gmail.com](https://www.google.com/search?q=mailto%3Apriyambaddubey2004%40gmail.com) · [github.com/priyam-dubey](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fpriyam-dubey)).

```

```