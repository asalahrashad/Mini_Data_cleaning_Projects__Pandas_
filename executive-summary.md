# Executive Architecture Summary

| Metadata | Value |
|---|---|
| **Document ID** | `ARC-00-01` |
| **Title** | Executive Architecture Summary |
| **Version** | `1.0.0` |
| **Status** | `Baseline Specification` |
| **Date** | `2026-12-05` |
| **Owner** | Chief Software Architect |
| **Related Documents** | [Project Context & Requirements](./project-context-and-requirements.md), [Scope & NFRs](./scope-and-non-functional-requirements.md), [Architecture Overview](../01-system-architecture/architecture-overview.md), [MVP Definition](../08-implementation/mvp-definition.md) |

---

## 1. Executive Purpose

This document presents the executive architectural summary of the **Evidence-Driven Economic Intelligence & Decision Support Platform (EDEI-DSP)**—an enterprise-grade AI, Data Engineering, and Quantitative Policy Analytics system aligned with the **ITIDA / Egyptian Ministry of Finance Impact Hackathon Track `DEC-03` (*Decision Compass / بوصلة القرار*)**.

The platform empowers fiscal policymakers, economic researchers, and treasury analysts to synthesize rapidly changing domestic and international macroeconomic indicators, track forecast revisions over time, reconcile conflicting institutional publications, execute reproducible quantitative scenario models, and author traceable, bilingual (Arabic & English) executive policy briefs—while preserving **unequivocal human decision authority**.

---

## 2. Core Architectural Thesis

Conventional enterprise AI deployments frequently fail in macroeconomic and sovereign fiscal contexts because they adopt an anti-pattern: attaching a conversational Large Language Model (LLM) directly to an uncurated vector database or giving an LLM unrestricted database access. In public finance, hallucinated budget sensitivities, conflated fiscal calendars, silent overwriting of historical forecasts, or unverified causal claims represent unacceptable institutional risks.

EDEI-DSP eliminates these failure modes through **five binding architectural pillars**:

1. **Strict Separation of Probabilistic Interpretation from Deterministic Computation**:
   > **The LLM interprets and coordinates. The Data Platform establishes data integrity. Analytical Engines perform calculations. The Evidence Layer establishes traceability. Humans retain decision authority.**
   No LLM ever computes financial totals, executes fiscal impact equations, generates unrestricted raw SQL, arbitrates conflicting official statistics silently, or approves policy recommendations.
2. **Eight-Layer Modular Architecture Without Premature Microservices**:
   The application core is delivered as a cleanly bounded **Modular Monolith** (FastAPI + Python), paired with an independent **Batch-First Data Engineering Platform** (Dagster + dbt + Polars) and unified **PostgreSQL (`pgvector` + FTS) + S3/Parquet** storage. Services remain cleanly separable when empirical scale demands it (`ADR-001`, `ADR-002`).
3. **Bitemporal Medallion Data Foundation & Non-Destructive Conflict Preservation**:
   Economic series flow through immutable **Bronze**, standardized/reconciled **Silver**, and analysis-ready **Gold** layers. Historical forecast vintages are strictly append-only (`valid_time` + `transaction_time`), and institutional disagreements (e.g., IMF vs. MoF vs. EIA) are preserved and explained rather than suppressed (`ADR-003`).
4. **Bilingual Page-Anchored Document Intelligence (`DEC-03` Compliant)**:
   Arabic and English PDFs pass through security scanning, native/OCR extraction, structured table capture, and multilingual hybrid retrieval (`pgvector` + lexical BM25 + cross-encoder reranking) retaining exact page, section, and table provenance (`ADR-005`, `ADR-008`).
5. **Claim-to-Evidence Ledger & Reproducible Analysis Runs**:
   Every analytical claim is typed (`VERIFIED_FACT`, `SOURCE_CLAIM`, `DERIVED_RESULT`, `MODEL_ESTIMATE`, `SCENARIO_OUTCOME`, `RECOMMENDATION`) and linked via explicit evidentiary edges (`DIRECT_SUPPORT`, `CONTRADICTORY`, `INSUFFICIENT_EVIDENCE`) to an immutable `Analysis Run` manifest capable of reproducing historical outputs months or years later.

---

## 3. Eight-Layer Platform Blueprint at a Glance

```text
+---------------------------------------------------------------------------------------------------+
| L1  EXPERIENCE LAYER          | Bilingual RTL/LTR Workspace, 11-Section Report Studio, Dashboards |
+---------------------------------------------------------------------------------------------------+
| L2  APPLICATION & ORCHESTRATION| FastAPI Gateway, OIDC/RBAC, Session Lifecycle, Section Rev Mgr  |
+---------------------------------------------------------------------------------------------------+
| L3  INTELLIGENCE LAYER        | Central AI Orchestrator (LangGraph), Guardrails, Output Verifier |
+---------------------------------------------------------------------------------------------------+
| L4  SPECIALIZED ENGINES       | [4A] Knowledge/RAG  | [4B] QuerySpec->SQL | [4C] Python Analytics |
+---------------------------------------------------------------------------------------------------+
| L5  EVIDENCE & DECISION       | Evidence Registry, Claim Ledger, Analysis Run Registry, HITL Sign-Off|
+---------------------------------------------------------------------------------------------------+
| L6  DATA & KNOWLEDGE FOUNDATION| Canonical Model, Semantic Layer, Unit/EGY_FY Engine, Vintages    |
+---------------------------------------------------------------------------------------------------+
| L7  DATA ENGINEERING PLATFORM | Dagster Batch Pipelines, Medallion (dbt/Polars), DQ, Lineage     |
+---------------------------------------------------------------------------------------------------+
| L8  SOURCE & STORAGE INFRA    | PostgreSQL + pgvector, S3/MinIO (Bronze/Parquet), Official APIs  |
+---------------------------------------------------------------------------------------------------+
  CROSS-CUTTING: Security (IAM/Vault/TLS) | Observability (OTel) | 11-Dim Evaluation Harness | DR
```

---

## 4. MVP Strategy & Generalization Path

To prove end-to-end architectural integrity without overbuilding unvalidated components, **Phase 1–6 MVP** targets an illustrative high-value vertical scenario directly aligned with Official DEC-03 Report Examples #2 and #6:

- **MVP Vertical Slice**: *"Assessing the Potential Impact of International Oil Price Changes (e.g., \$70 to \$90/bbl) on Egypt's Public Finances."*
- **What the MVP Demonstrates**:
  - Live ingestion of EIA/World Bank/IMF oil prices & forecasts alongside MoF Monthly Financial Reports and CBE indicators.
  - Preservation of forecast vintages (e.g., comparing prior vs. revised oil/deficit projections) and Egypt's statutory fiscal year (`EGY_FY` July 1–June 30) alignment.
  - Bilingual (Arabic/English) hybrid document retrieval with page-level PDF table citations.
  - A transparent, multi-channel **deterministic Oil Price Fiscal Impact Model (`v1.0.0`)** that explicitly surfaces missing parameters as `DataGap` records rather than fabricating elasticities.
  - An interactive 11-section DEC-03 executive report supporting analyst notes, section locking, targeted section regeneration, contradiction exposure, and formal human approval.
- **Enterprise Generalization**: The underlying `QuerySpec`, Semantic Layer, Canonical Data Model, and declarative Python Model Registry are inherently domain-agnostic, enabling rapid subsequent onboarding of the remaining DEC-03 challenges (global interest-rate debt-service sensitivity, food/fertilizer import shocks, fuel-subsidy cost-benefit analysis, and external debt sustainability).

---

## 5. Architecture Readiness & Governance Highlights

1. **Independent 11-Dimension Evaluation**: Quality is never collapsed into a single accuracy percentage. Automated CI/regression suites evaluate Data Extraction, Document Understanding, Retrieval, Citation, Numerical Accuracy, Temporal Accuracy, Economic Validity, Scenario Consistency, Grounding, Security, and Operational Reliability against a curated **Golden Evaluation Dataset**.
2. **Sovereign Deployment Flexibility**: Designed in containerized Docker modules capable of running locally for hackathon demonstration, in sovereign Egyptian government data centers (on-premise or local cloud), or in managed cloud Kubernetes environments with zero vendor lock-in.
3. **Explicit Unknowns & Engineering Discipline**: All performance targets, storage projections, and phase effort estimates in this package are documented as design assumptions and proposed engineering targets pending empirical benchmarking—zero fabricated metrics or unverified economic coefficients appear in this specification.

---

## 6. Navigation Guide for Decision-Makers & Reviewers

| Reader Profile | Recommended Starting Documents |
|---|---|
| **Executive Sponsor / Policy Leadership** | [Executive Summary](./executive-summary.md) → [Project Context & Requirements](./project-context-and-requirements.md) → [MVP Definition](../08-implementation/mvp-definition.md) → [Human-in-the-Loop](../05-evidence-and-decision/human-in-the-loop.md) |
| **Enterprise / Chief Architects** | [Architecture Overview](../01-system-architecture/architecture-overview.md) → [Logical Component Architecture](../01-system-architecture/logical-component-architecture.md) → [ADR-001..008](../09-architecture-decisions/ADR-001-architecture-style.md) → [Architecture Review Checklist](../appendices/architecture-review-checklist.md) |
| **Data & Analytics Engineers** | [Medallion Architecture](../02-data-architecture/medallion-architecture.md) → [Canonical Data Model](../02-data-architecture/canonical-economic-data-model.md) → [Temporal & Vintage Management](../02-data-architecture/temporal-and-vintage-management.md) → [Source Reconciliation](../02-data-architecture/source-reconciliation.md) |
| **AI / ML & Search Engineers** | [Document Processing](../03-document-intelligence/document-processing-architecture.md) → [Hybrid Retrieval](../03-document-intelligence/hybrid-retrieval-architecture.md) → [AI Orchestration](../04-ai-and-intelligence/orchestration-and-agent-design.md) → [Analytical Engine](../04-ai-and-intelligence/analytical-intelligence-engine.md) |
| **Security, Governance & QA Leads** | [Security Architecture](../07-governance-and-operations/security-architecture.md) → [Data Governance](../07-governance-and-operations/data-governance.md) → [Testing & Evaluation](../07-governance-and-operations/testing-and-evaluation.md) |

---

## 7. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| `1.0.0` | `2026-12-05` | Chief Software Architect | Initial executive architecture summary. |
