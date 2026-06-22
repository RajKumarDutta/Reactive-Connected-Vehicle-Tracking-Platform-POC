# Reactive Connected Vehicle Tracking Platform

## Documentation Index

| Step | Document | Purpose |
|------|----------|----------|
| 01 | [Business Understanding](docs/01-business-understanding.md) | Understand the connected vehicle domain, stakeholders, and business objectives |
| 02 | [Problem Statement](docs/02-problem-statement.md) | Challenges with traditional synchronous processing and telemetry ingestion |
| 03 | [Functional Requirements](docs/03-functional-requirement.md) | System capabilities and business features |
| 04 | [Non-Functional Requirements](docs/04-non-functional-requirement.md) | Scalability, latency, reliability, throughput, and availability requirements |
| 05 | [High-Level Design](docs/05-hld-diagram.md) | Architecture diagram and component interactions |
| 06 | [Open Questions & Assumptions](docs/06-open-suggestion-questions.md) | Clarifications, assumptions, risks, and future discussions |
| 07 | [Proposed Solution](docs/07-proposed-solution.md) | Reactive architecture, Kafka integration, and implementation approach |
| 08 | [Business Outcomes](docs/08-business-outcomes.md) | Expected business value, cost savings, scalability benefits, and operational improvements |
| 09 | [Conclusion](docs/09-conclusion.md) | Summary, achievements, learnings, and next steps |

---

## Reading Order

For best understanding, read the documents in the following order:

1. Business Understanding
2. Problem Statement
3. Functional Requirements
4. Non-Functional Requirements
5. High-Level Design
6. Open Questions & Assumptions
7. Proposed Solution
8. Business Outcomes
9. Conclusion

---

## POC Objectives

This Proof of Concept demonstrates how Reactive Programming and Event-Driven Architecture can efficiently process high-volume vehicle telemetry streams using:

- Spring WebFlux
- Project Reactor
- Apache Kafka
- PostgreSQL
- Docker

Key focus areas:

- Real-time telemetry processing
- Reactive Streams
- Backpressure Handling
- Event-Driven Architecture
- Horizontal Scalability
- Resource Efficiency
