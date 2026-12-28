# MCP Tools for AI Agent Portfolio Monitoring

Synthetic-data learning project built to prepare for the Bitpanda internship. Not production or employer work.

## Problem
Exposed portfolio and asset queries as well described MCP style tools with strict schemas, so AI agents call them safely and predictably.

## Approach
- Added guardrails rejecting ambiguous assets and stale prices, preventing confident but wrong agent answers about customer holdings.
- Evaluated agent tool selection on labelled scenarios, measuring accuracy and failure modes before any customer facing use.

## Architecture
```mermaid
flowchart LR
 A[Synthetic records] --> B[Validation and deduplication]
 B --> C[Grouped analytics]
 C --> D[Summary and flags]
 B --> E[Monitoring: flagged rate]
```

## Run
`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring
Accepted count, flagged identifiers, per-group count, total and mean. In production: freshness, flagged rate, latency and drift alerts.
