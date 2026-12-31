---
protocol: along
protocol_version: "4.9.1"
slug: server-rendering-rules
type: docs
status: done
completed: 2026-12-31
priority: medium
created: 2026-12-31
updated: 2026-12-31
agent: claude-code
tags: []
blocked_by: []
related: []
plan_status: needs-approval
---

# Rules for server rendering (SSR)

The document described how the library behaves during SSR, but not what an author of a component must avoid.

## Requirements
- REQ-1: The SSR section of `docs/topic--04-react-integration.md` MUST say what a component must not read in the first render and what `onReady` loads.
- REQ-2: `AGENTS.md` MUST contain the short version.

## Acceptance Criteria
- [x] The documents say it, links work, nothing refers to a particular application
- [x] No code changes, so there are no tests
