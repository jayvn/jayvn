# Jay Nair

**Tech Lead & Quantitative Systems Engineer (11+ yrs)** · Regulated Finance, Insurance & Reinsurance · **Databricks / Delta Lake / Azure** · **Applied AI Systems** (MCP, Hybrid RAG, Guardrails, LLM Evals)

I design and ship high-reliability quantitative data platforms, cloud architectures, and audited agentic AI workflows—moving institutional pipelines from brittle scripts and ad-hoc LLM prototypes to deterministic, reproducible, compliance-ready systems.

---

### Featured Systems & Open-Source Work

| Project | Stack | Focus & Measured Highlights |
|---|---|---|
| **[`lakehouse-audit-agent`](https://github.com/jayvn/lakehouse-audit-agent)** | Python · Delta Lake · DuckDB · FastMCP · Hybrid RAG | Regulated-finance agentic audit workbench enforcing a strict **deterministic-vs-LLM boundary** (zero LLM arithmetic), exact `doc#section` citations, SHA-256 human-in-the-loop (HITL) Delta Lake time-travel approval gates, **24/24 CI evals**, and **90% R@1 / 100% R@3** hybrid retrieval ablation. |
| **[`llm-cascade-router`](https://github.com/jayvn/llm-cascade-router)** | Python · NumPy · Pydantic · OpenAI-compatible | Cost-, latency-, and guardrail-bounded **3-tier LLM router**: local Swiss/EU PII & secret redaction (AHV, MOD-97 IBAN, Luhn cards, API keys) → deterministic rules → temperature-calibrated classifier (**ECE 0.214 → 0.059**) → schema-validated frontier LLM with BudgetGuard & CircuitBreaker (**-55.4% cost at 1.000 Macro-F1 & 1.000 P0 recall, 0 PII leaks**). |
| **[`PhoenixSimulation`](https://brownian.fly)** | Rust · WebAssembly (310 KB) | Thermal simulation engine & 3D G-code viewer for FFF 3D printing compiled from Rust to 310 KB browser WebAssembly, replacing 512 GB cloud batch VMs while flagging cold bonds and warp risk. |
| **[`sprocket`](https://github.com/jayvn/sprocket)** | Android · Kotlin · TypeScript · CLI | Mobile-first agent client and workflow runner for supervising coding & research agents on the go. |
| **[`renderco.de`](https://renderco.de)** | HTML · ES Modules · PWA | Zero-build static Progressive Web App gallery for offline-capable engineering utilities. |

---

### Core Architecture Focus

- **Data & Lakehouse Engineering:** Databricks, Apache Spark, Delta Lake, DuckDB, Azure Cloud, CI/CD, Infrastructure as Code
- **Quantitative & Regulated Finance:** Performance attribution (TWR/XIRR), IFRS 9 ECL & Solvency/FINMA-style audit controls, institutional cashflow reconciliation, high-throughput Rust/Python/C++ compute
- **Applied AI Systems:** Model Context Protocol (MCP) tool boundaries, Hybrid RAG with citation verification, post-hoc probability calibration, PII redaction, circuit-breaker inference economics, and deterministic CI eval harnesses

---

**Links:** [renderco.de](https://renderco.de) · [brownian.fly](https://brownian.fly) · [LinkedIn](https://linkedin.com/in/jnair19/)
