# Jay Nair

**Tech Lead & Quantitative Systems Engineer (11+ yrs)** · Regulated Finance, Insurance & Reinsurance · **Databricks / Delta Lake / Apache Iceberg / Azure** · **Applied AI & Data Governance** (MCP, Hybrid RAG, Policy-as-Code, OpenLineage/OTel, LLM Evals)

I design and ship high-reliability quantitative data platforms, governed lakehouse architectures, and audited agentic AI workflows—moving institutional pipelines from brittle scripts and ad-hoc LLM prototypes to deterministic, reproducible, compliance-ready systems.

---

### Featured Systems & Open-Source Work

| Project | Stack | Focus & Measured Highlights |
|---|---|---|
| **[`lakehouse-governance-plane`](https://github.com/jayvn/lakehouse-governance-plane)** | Python · Apache Iceberg v2 · DuckDB · OpenLineage · OpenTelemetry · Helm · Terraform | Fail-closed CH-nFADP/GDPR streaming governance control plane: partitioned WAL + crash-safe offsets/DLQ, purpose-bound PII de-identification & k-anonymity/l-diversity (**0 PII leaks**, **48** RAG prompt/SQL injections blocked), Iceberg v2 time-travel, **7/7** `sqlglot`-validated Snowflake governance DDLs, PSI/KS drift retrain triggers, and K8s Helm + AWS `eu-central-2` Terraform IaC (**4,335 ev/s**, **21/21 CI tests**, 3/3 CI jobs green). |
| **[`lakehouse-audit-agent`](https://github.com/jayvn/lakehouse-audit-agent)** | Python · Delta Lake · DuckDB · FastMCP · Hybrid RAG | Regulated-finance agentic audit workbench enforcing a strict **deterministic-vs-LLM boundary** (zero LLM arithmetic), exact `doc#section` citations, SHA-256 human-in-the-loop (HITL) Delta Lake time-travel approval gates, **24/24 CI evals**, and **90% R@1 / 100% R@3** hybrid retrieval ablation. |
| **[`llm-cascade-router`](https://github.com/jayvn/llm-cascade-router)** | Python · NumPy · Pydantic · OpenAI-compatible | Cost-, latency-, and guardrail-bounded **3-tier LLM router**: local Swiss/EU PII & secret redaction (AHV, MOD-97 IBAN, Luhn cards, API keys) → deterministic rules → temperature-calibrated classifier (**ECE 0.214 → 0.059**) → schema-validated frontier LLM with BudgetGuard & CircuitBreaker (**-55.4% cost at 1.000 Macro-F1 & 1.000 P0 recall, 0 PII leaks**). |
| **[`PhoenixSimulation`](https://brownian.fly)** | Rust · WebAssembly (310 KB) | Thermal simulation engine & 3D G-code viewer for FFF 3D printing compiled from Rust to 310 KB browser WebAssembly, replacing 512 GB cloud batch VMs while flagging cold bonds and warp risk. |
| **[`sprocket`](https://github.com/jayvn/sprocket)** | Android · Kotlin · TypeScript · CLI | Mobile-first agent client and workflow runner for supervising coding & research agents on the go. |
| **[`renderco.de`](https://renderco.de)** | HTML · ES Modules · PWA | Zero-build static Progressive Web App gallery for offline-capable engineering utilities. |

---

### Core Architecture Focus

- **Data, Governance & Lakehouse Engineering:** Databricks, PySpark, Delta Lake, Apache Iceberg v2, DuckDB, OpenLineage v2, OpenTelemetry, Snowflake governance DDL, Azure, Docker/Helm/Terraform IaC, CI/CD
- **Quantitative & Regulated Finance:** Performance attribution (TWR/XIRR), IFRS 9 ECL & CH-nFADP/GDPR/FINMA-aligned audit controls, institutional cashflow platforms, high-throughput Python/C++/Rust/Julia compute
- **Applied AI & MLOps Systems:** Model Context Protocol (MCP) tool boundaries, Hybrid RAG with injection guards & citation verification, post-hoc probability calibration, PSI/KS drift detection, PII redaction, circuit-breaker inference economics, and deterministic CI eval harnesses

---

**Links:** [renderco.de](https://renderco.de) · [brownian.fly](https://brownian.fly) · [LinkedIn](https://linkedin.com/in/jnair19/)
