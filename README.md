# Tanmay Upadhyay

**Staff AI & Platform Engineering | Distributed Systems | Forward Deployed Engineering | Google Cloud**

I design and deliver production AI agents, retrieval-augmented generation (RAG) platforms and distributed cloud systems. My résumé reflects 9.5 years of engineering experience across AI architecture, cloud delivery, reliability and technical leadership, translating ambiguous client requirements into measurable production outcomes.

[LinkedIn](https://www.linkedin.com/in/tanmay-upadhyay-660ab181/) · [Engineering portfolio](https://tanny30.github.io/) · [GitHub repositories](https://github.com/TANNY30?tab=repositories)

## Selected professional impact

| Engineering area | Résumé-reported outcome |
| --- | --- |
| AI SaaS delivery | Insurance document processing reduced from weeks to 24 hours |
| Enterprise agents | Company research and risk assessment for 100 quantitative analysts |
| AI serving | ≤10 s cold starts; steady-state p99 latency below 4 s |
| Distributed streaming | 22,000+ messages/sec with Dataflow and Pub/Sub |
| Data platform reliability | Monitoring and alerting across 15 workflows; 8% lower operational cost |
| Technical leadership | Led teams of up to 14 engineers; ~95% fewer critical production incidents in one engagement |

## Selected public engineering work

### [Chronos — Durable Workflow Engine](https://github.com/TANNY30/Workflow-engine)

Kotlin orchestration server, Python replay SDK and PostgreSQL-backed state. The design uses immutable execution history, leased tasks, durable timers, stable idempotency keys and stale-worker fencing. The two reference workloads demonstrate financial compensation and remote multi-agent coordination.

- At-least-once delivery; effectively-once downstream effects when the destination atomically deduplicates requests.
- Repository-reported local benchmark: 6.19 workflows/s for 40 concurrent two-activity workflows; 1.146 s cold JVM recovery.
- Documented failure-injection scenarios, deployment infrastructure, and architectural limits.

[Design trade-offs](https://github.com/TANNY30/Workflow-engine/blob/main/TRADEOFFS.md) | [Test guide](https://github.com/TANNY30/Workflow-engine/blob/main/HOW_TO_TEST.md)

### [StoryNarrator — AI Video Pipeline](https://github.com/TANNY30/ai_story_creator)

Python pipeline and HTTP service for converting structured scripts into narrated videos. Independent audio and visual generation, resumable asset checkpoints, quota-aware retries, bounded visual context, and local FFmpeg assembly.

- Documented eight-scene sample: 87,182 tokens and INR 145.19 model cost.
- Cached local re-stitch: no additional model calls or model charges when all assets exist.
- Per-stage token, cost and execution telemetry.

## Additional projects

- [Transaction Capture Web App](https://github.com/TANNY30/Transaction-Web-App-FastAPI-React.js) — React, FastAPI and SQLAlchemy.
- [RSS Feed Processor](https://github.com/TANNY30/RSSFeed) — Java and Gradle.

## Engineering expertise

- **AI & agents:** Vertex AI Agent Engine, Google ADK, A2A, RAG, embeddings, retrieval optimization.
- **Cloud & distributed systems:** GCP, Pub/Sub, Dataflow, BigQuery, Airflow, Apache Beam, Cloud Run, Cloud Functions.
- **Platform delivery:** Terraform, Docker, CI/CD, Python, SQL, REST APIs and event-driven architecture; Kotlin and Java in public projects.
- **Reliability:** tail latency, fault tolerance, observability, data quality, disaster recovery and cost optimization.

## Certifications

- Google Cloud Professional Machine Learning Engineer
- Google Cloud Professional Data Engineer

## Engineering principles

Make failure semantics explicit. Choose infrastructure based on constraints. Measure outcomes, document trade-offs and make verification reproducible. Build systems other engineers can operate and extend.

*Professional outcomes are reported in my résumé. Public project metrics are reported in the linked repositories; they are not independently verified production SLAs. The portfolio link becomes active after GitHub Pages is published.*
