# Ticket Protocol

**The open standard for machine-readable work in Git.**

Tickets are Markdown. State is YAML. History is Git.

## Why

Agents execute well, but they don't reliably preserve backlog state across runs. Ticket turns work into a durable system of record that agents can read and write deterministically.

- **No lost context** — between runs, machines, or sessions
- **Inspectable and diffable** — work is reviewable in any Git tool  
- **Git history is the audit trail** — every state change is a commit

## The Protocol

See [PROTOCOL.md](./PROTOCOL.md) for the full specification.

### Quick Overview

```
.tickets/
├── config.yml          # Repository settings
├── index.json          # Computed index (derived, disposable)
├── template.md         # Default ticket template
└── tickets/
    └── 01ABC123....md  # Individual tickets (ULID filenames)
```

Each ticket is a Markdown file with YAML frontmatter:

```markdown
---
id: 01ABC123XYZ...
title: Implement feature X
state: in_progress
priority: p1
labels:
  - backend
assignee: agent:claude
---

## Problem
...

## Acceptance Criteria
- [ ] ...
```

### States

`backlog` → `ready` → `in_progress` → `done`

(With `blocked` as an escape hatch from any state.)

## License

**CC0 1.0 Universal** — Public domain. No attribution required.

The protocol is intentionally unencumbered so that any tool, agent, or organization can implement it freely.

## Implementations

- **CLI**: [ticket-cli](https://github.com/pwa-bot/ticket-cli) — Reference implementation
- **Dashboard**: [ticket.app](https://ticket.app) — Web interface

## Contributing

Issues and PRs welcome. The spec aims to stay minimal — additions should have strong use cases across multiple implementations.
