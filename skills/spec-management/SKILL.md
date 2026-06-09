---
name: spec-management
description: Use when writing a new design decision, reading current domain knowledge before implementing, or consolidating accumulated spec events into a domain snapshot. Use before adding any spec document to the project.
---

# Spec Management

## Overview

Design knowledge accumulates as **events** (incremental spec files) that periodically get **consolidated** into a domain snapshot (`state.md`). This mirrors event sourcing: events are the log, `state.md` is the materialized view. Old events are archived, never deleted.

Each **domain** owns its knowledge independently. A `global` domain tracks only cross-domain interactions and dependencies — never domain internals.

## Directory Structure

```
docs/superpowers/specs/
  global/             ← cross-domain interactions + dependency map only
    state.md
    events/
    archive/
  <domain>/           ← one directory per concern (state, images, books, …)
    state.md          ← current consolidated truth
    events/           ← open spec-events (YYYY-MM-DD-<topic>.md)
    archive/          ← processed events (moved here after consolidation)
```

**Event file naming:** `YYYY-MM-DD-<short-topic>.md`  
**state.md** is the only file agents read by default — events are the audit trail.

## Two Modes

### Mode 1: Write a Spec-Event

Use when adding a new design decision, extending an existing concept, or correcting a previous understanding.

```
1. Identify the domain (or create a new one)
2. Read domain's state.md — understand current truth before writing
3. Check events/ for recent unprocessed decisions on the same topic
4. Write events/YYYY-MM-DD-<topic>.md as a DELTA — only what changes
   - Reference state.md sections by heading, don't repeat them
   - State what replaces or extends what
5. If state.md doesn't exist yet: write it as the first consolidated snapshot
6. Update global/state.md if this event adds or changes a cross-domain dependency
```

**Anti-pattern:** Writing a full redesign as an event. Events are deltas. If the change is large enough to replace most of state.md, that's a consolidation trigger, not a new event.

### Mode 2: Consolidate a Domain

Use when `events/` has 3+ unprocessed events, or when state.md feels out of date.

```
1. Read state.md (current snapshot baseline)
2. Read all files in events/ in chronological order
3. Apply each event as a delta to build the new state
4. Write updated state.md — the single source of truth
5. Move all processed events to archive/
6. If dependencies changed: update global/state.md
```

**Rule:** Never delete archived events. They are the audit trail for understanding why state.md looks the way it does.

## Domain Boundaries

| Domain | Owns |
|---|---|
| `global` | Which domains exist, how they interact, shared interfaces |
| `state` | Where data lives (DB/HF/Drive), env matrix (dev/prod/CI/VMs), sync |
| `image-gen` | Image creation paths and their capabilities/costs |
| `library` | Media display, grouping, thumbnails, filtering |
| `books` | Books integration, YAML, knowledge graph |
| `video` | Video generation, frame extraction |
| `brain` | Knowledge capture, memories, app-side spec viewer |
| `spec-management` | This skill — the spec system itself |

Add new domains when a concern has no clear home. Keep domains narrow: if two domains always change together, they may be one domain.

## global/state.md Format

```markdown
# Domain Map

## Domains
- `state` — [one-line purpose]
- `images` — [one-line purpose]
…

## Cross-Domain Dependencies
- `library` reads HF image metadata from `state`
- `image-gen` writes events consumed by `state` sync
…

## Shared Interfaces
- HFMetadataEntry — defined in `state`, consumed by `library`, `image-gen`
…
```

## When NOT to Use This Skill

- Ephemeral notes, session thoughts → use brain-capture instead
- Implementation details already expressed in code → code is the spec
- CLAUDE.md project conventions → stay in CLAUDE.md

## Common Mistakes

| Mistake | Fix |
|---|---|
| Writing full redesign as an event | If > 50% of state.md changes, consolidate first, then write event |
| Reading events/ instead of state.md | state.md is current truth — events are delta-only |
| Putting cross-domain details in a domain spec | Cross-domain interactions belong in global/state.md |
| Deleting archived events | Archive = audit trail. Never delete. |
| One mega-spec for the whole project | Split by domain. global/ tracks dependencies, not details. |
