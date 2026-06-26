# PRD: Medical Document Review — Audit & Configuration System

## Problem

Medical document review throughput is too slow, and there is unacceptable inconsistency between reviewers when categorizing and summarizing medical documents. This creates downstream delays and rework for adjusters and payment systems.

## Users

- **Devs** — configure and maintain review rules, accuracy targets, speed thresholds, and other system parameters. Need all knobs to be adjustable without code changes.
- **Auditors** — review the output (summaries/categories) produced by the system. Need clear, consistent, and traceable output to validate against.
- **Downstream consumers** — adjusters and payment systems that consume the generated summaries and categories. Need reliable, consistent output they can act on without re-reviewing source documents.

## Success criteria

- **Configurability** — all accuracy targets, speed targets, and other success thresholds must be adjustable by devs (not hardcoded). No single "one size fits all" metric.
- **Throughput improvement** — measurable reduction in per-document review time vs. current baseline.
- **Reviewer consistency** — measurable reduction in inter-reviewer variance (e.g., same document → same category/summary across auditors).

## Out of scope

- Fraud detection
- Direct EHR / provider integration
- Making payment or adjudication decisions
- Handling non-medical document types (e.g., legal, financial, general correspondence)