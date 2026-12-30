---
protocol: along
protocol_version: "4.9.1"
slug: server-rendering-rules
type: docs
status: in-progress
priority: medium
created: 2026-12-31
updated: 2026-12-31
agent: claude-code
tags: []
blocked_by: []
related: []
---

# Rules for server rendering (SSR)

The landing page of an application is rendered on the server with Astro. The document described how the library behaves
there, but had no rules for authors of components.

## Requirements
- REQ-1: `docs/topic--04-react-integration.md` MUST say how a component gets data, texts and the language on the server, what must not be read in the first render, how islands share one bus, and MUST contain an example.
- REQ-2: `AGENTS.md` MUST contain the short version.

## Acceptance Criteria
- [x] Both documents say it, links work
- [x] No code changes, so there are no tests
