# Agent Coordination Plugin

> **This plugin moved.** It now lives in [agent-coordination-toolkit](https://github.com/naomijnguyen/agent-coordination-toolkit), which has the newest version. Installs from this repository still work, but they won't get updates. To switch:
>
> ```text
> /plugin marketplace remove 5-agents-1-repo
> /plugin marketplace add naomijnguyen/agent-coordination-toolkit
> /plugin install 5-agents-1-repo@5-agents-1-repo
> ```

The plugin is still called `5-agents-1-repo`.

**Five agents, one repo.** A Claude Code plugin for coordinating parallel coding agents
working in the same repository without overwriting each other's assumptions.

Bootwitch AGENTS turns a multi-agent repair or implementation into an evidence-producing workflow. It gives each agent bounded ownership, keeps cross-agent communication in an append-only ledger, and reserves architecture reconciliation for one integration lead.

The method grew out of **Bootwitch Doctor**, a five-agent repository repair experiment. The useful part was not simply running several agents at once. It was making their dependencies, handoffs, and proof visible enough to integrate safely.

## What It Provides

- current, backward, and target architecture traces;
- bounded assignment templates;
- project-specific agent notes;
- evidence-backed handoffs;
- append-only shared notes for cross-agent messages;
- a documentation ledger for every project touched by a session;
- evidence-based README, architecture-diagram, and technical-note updates;
- mutable status reports maintained by an integration lead;
- scripts for creating sessions and safely appending shared notes.

## Install

```bash
/plugin marketplace add naomijnguyen/agent-coordination-plugin
/plugin install 5-agents-1-repo
```

Invoke the skill with `/bootwitch-agents`.

For Codex, or to install as a plain skill without the plugin system, use the sibling
repository [agent-coordination-toolkit](https://github.com/naomijnguyen/agent-coordination-toolkit).

## Start A Session

```bash
plugins/5-agents-1-repo/skills/bootwitch-agents/scripts/start_session.sh \
  storage-repair \
  architect storage boundary runtime verification
```

The generated directory contains shared architecture, documentation, and status files plus separate assignment, notes, and handoff documents for each agent. The session overview agent keeps project documentation synchronized; the architecture/integration lead reviews and performs authorized versioning, commits, and pushes.

## Append A Cross-Agent Note

Prepare an entry using `templates/shared-note-entry.md`, then append it through the lock-protected helper:

```bash
plugins/5-agents-1-repo/skills/bootwitch-agents/scripts/append_shared_note.sh \
  plugins/5-agents-1-repo/skills/bootwitch-agents/sessions/2026-09-16-storage-repair/handoffs/shared_notes.md \
  /tmp/agent-note.md
```

Existing entries are never rewritten. Corrections are new entries that reference the entry they supersede.

## Repository Layout

```text
.
├── .claude-plugin/marketplace.json
├── config/{claude,openai}.yaml
└── plugins/5-agents-1-repo/
    ├── .claude-plugin/plugin.json
    └── skills/bootwitch-agents/
    ├── SKILL.md
    ├── OVERVIEW.md
    ├── ARCHITECTURE.md
    ├── handoffs/shared_notes.md
    ├── scripts/
    ├── sessions/
    └── templates/
```

See [OVERVIEW.md](plugins/5-agents-1-repo/skills/bootwitch-agents/OVERVIEW.md) for the working method and [ARCHITECTURE.md](plugins/5-agents-1-repo/skills/bootwitch-agents/ARCHITECTURE.md) for the coordination flow and file-authority model.

## Design Principles

1. Map before editing.
2. Fix connections, not only components.
3. Give every agent bounded ownership.
4. Preserve cross-agent history through append-only notes.
5. Require success, failure, and runtime evidence.
6. Reconcile accepted state through one integration lead.
7. Update touched-project documentation from accepted evidence.
8. Keep shared-checkout Git operations serial and owned by the integration lead.

## Where to edit

[agent-coordination-toolkit](https://github.com/naomijnguyen/agent-coordination-toolkit) is the single source for the skill. This repository only packages it as a plugin, so do not edit the files under `plugins/5-agents-1-repo/skills/` here. With both repositories checked out side by side, run `./sync.sh --apply` to copy changes across and `./sync.sh --check` to confirm they match.

## Copyright

Copyright (c) 2026 Jennifer Naomi Nguyen. All rights reserved. Third-party components remain under their own licenses.

Created by Jennifer Naomi Nguyen, built in collaboration with Claude Opus 5 (Anthropic) and Codex, running GPT-5.6 Sol (OpenAI). The coordination method it describes was developed by working with both.
