# Tanmay Upadhyay

**Distributed Systems | Backend & Platform Engineering | Applied AI Infrastructure**

I explore engineering problems at the intersection of reliable execution, pragmatic architecture and observable AI systems. My public projects focus on failure recovery, correctness, operational simplicity and cost-conscious automation.

## Selected engineering work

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

## Engineering principles

Design around explicit failure semantics. Choose infrastructure based on constraints. Measure outcomes and document trade-offs. Keep verification reproducible.

*Metrics are reported in the linked repositories; they are not independently verified production SLAs.*
