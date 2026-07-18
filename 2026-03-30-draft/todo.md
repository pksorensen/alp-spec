# Assembly Line Spec — TODO & Progress

## Document Status

| Document | Status | Notes |
|---|---|---|
| `README.md` | DRAFT | ALP name added |
| `spec/01-overview.md` | DRAFT | Full content written |
| `spec/02-concepts.md` | DRAFT | Full glossary written |
| `spec/03-assembly-lines.md` | DRAFT | Full content written |
| `spec/04-stations.md` | DRAFT | Real schema from implementation |
| `spec/05-tasks.md` | DRAFT | Full lifecycle + real fields |
| `spec/06-transition-rules.md` | DRAFT | v1 + agentic conditions future section |
| `spec/07-server.md` | DRAFT | Real API surface, auth WIP noted |
| `spec/08-client.md` | DRAFT | Completion schema, polling, auth |
| `spec/09-operator.md` | DRAFT | Completion signaling, vibecast pattern, sandbox note |
| `spec/10-agent.md` | DRAFT | Assembly Line Repository, exit codes |
| `spec/11-security.md` | DONE | Runner security model, credential server, egress proxy, DMZ human gate |
| `spec/12-fan-out-join.md` | DRAFT | v1.1 Fan-Out/Join extension — parent-as-join, settle rules, join release, shared repository |
| `diagrams/architecture.drawio` | DONE | 4-role system architecture diagram |
| `diagrams/task-lifecycle.drawio` | DONE | State machine with all transitions |
| `diagrams/client-server-flow.drawio` | DONE | 9-step sequence diagram with phase bands |
| `diagrams/security-sandbox.drawio` | DONE | Host/sandbox boundary with runner, devcontainer, agent layers |
| `diagrams/security-credential-flow.drawio` | DONE | Sequence: token request, workload identity check, JIT token, proxy call, token swap |
| `diagrams/security-egress-proxy.drawio` | DONE | DMZ zones: sandbox → runner egress → external services; human gate |
| `diagrams/security-coolify-example.drawio` | DONE | End-to-end swimlane: build → registry push → human-gated Coolify deploy |
| `examples/vibecheck.md` | DONE | Full 8-station pipeline, all prompts complete |
| `examples/hello-world.md` | DONE | Minimal 2-station example with curl + step table |
| `examples/coolify-registry-deploy.md` | DONE | Credential-gated build + deploy example with Coolify + ghcr.io |
| `examples/fan-out-join.md` | DRAFT | 4-station research line: SCOPE fan-out → RESEARCH children → SYNTHESIZE join → DELIVER |

---

## Milestones

- [x] **M1 — Skeleton complete**: All documents have intent + section headings + embedded questions
- [x] **M2 — Core concepts written**: specs 01–06 have complete content
- [x] **M3 — Protocol specs written**: specs 07–10 have complete content (implementable)
- [x] **M4 — Diagrams drawn**: all three drawio files have proper diagrams
- [x] **M5 — Examples complete**: vibecheck + hello-world are fully worked examples
- [x] **M6 — Publishable**: `/spec/` route live — sidebar nav, markdown rendering, syntax highlighting
- [x] **M7 — Security model**: spec/11 written; 4 drawio diagrams; coolify-registry-deploy example; concepts + runner + operator updated

---

## Open Questions

### Remaining

*(no open questions)*

---

## Resolved Questions

| Q | Question | Decision | Date |
|---|---|---|---|
| Q1  | Formal protocol name? | **Assembly Line Protocol (ALP)** | 2026-03-30 |
| Q13 | Standardise MCP completion tool? | **Yes — `complete_station` tool; Operator MUST expose MCP server** | 2026-03-30 |
| Q2 | Name for the Operator role? | **Operator** (Station Operator in long form) | 2026-03-30 |
| Q3 | Linearity — constraint or design? | v1 constraint — open to future branching | 2026-03-30 |
| Q4 | Default flow without Transition Rules? | Auto-advance on success; halt on failure | 2026-03-30 |
| Q5 | Task Card schema? | `title` + `description` (markdown). Free-form in v1. | 2026-03-30 |
| Q6 | Transition Rule conditions? | Outcome-only in v1 (success/failure/cancelled/any). Agentic + hook conditions documented as v2 direction. | 2026-03-30 |
| Q7 | Auth standard? | Bearer token required; token issuance is server's business. Flagged as WIP in spec. | 2026-03-30 |
| Q8 | Polling latency? | Short-poll as required baseline; SSE as optional extension | 2026-03-30 |
| Q9 | Completion signal? | Process exit code + defined outcome schema. Operator elicitation method is implementation detail. | 2026-03-30 |
| Q10 | Label matching semantics? | Runner's labels must be a superset of Station's required labels | 2026-03-30 |
| Q11 | Multiple Agent Definitions per Station? | No — one Agent Definition per Station in v1 | 2026-03-30 |
| Q12 | Station output passing? | Assembly Line Repository only *(amended 2026-07-04: a Child Task shares its parent's Assembly Line Repository — see Decisions Log)* | 2026-03-30 |

---

## Decisions Log

| Date | Decision | Rationale |
|---|---|---|
| 2026-03-30 | Steps inside an Assembly Line → **Stations** | Fits factory metaphor; already used in vibecheck |
| 2026-03-30 | Flow control rules → **Transition Rules** | Clean, precise; maps to manufacturing concept |
| 2026-03-30 | Generic client role → **Runner** | Distinguishes client (infra) from agent (AI); 1:N possible |
| 2026-03-30 | Folder location → `assembly-line/` at repo root | Mirrors tools-registry/ precedent |
| 2026-03-30 | Wire protocol → HTTP short-poll + Bearer token | Confirmed from pks-cli C# source |
| 2026-03-30 | Current scope → Linear assembly lines only | Will revisit branching in a future version |
| 2026-03-30 | Protocol name → **Assembly Line Protocol (ALP)** | Parallels MCP naming; clean acronym |
| 2026-03-30 | Stage Repository → **Assembly Line Repository** | Renamed to reflect that it belongs to the Assembly Line, not a generic staging area |
| 2026-03-30 | Transition conditions v1 → outcome-only | Matches current implementation; agentic conditions reserved for v2 |
| 2026-03-30 | Agentic conditions concept → document as v2 direction | Two types: agentic (LLM evaluator) + hook (script). Blocked task returns to current station with feedback. |
| 2026-07-04 | Fan-Out/Join added as **v1.1** (spec/12) | The one sanctioned parallelism carve-out to the Linearity Constraint. Parent-as-join model: the spawning Task waits (`held`) until every Child Task has Settled; join release is at-most-once. Written from the reference implementation. |
| 2026-07-04 | Child Tasks **share the parent's Assembly Line Repository** — amends Q12 | Smallest coherent delta to "Assembly Line Repository only": children inherit the parent's repository at spawn and write under `reports/children/<slug>/`, so the Join Station reads all child artifacts from the one repo. Per-child repos would leave the join agent with no URL/token for child outputs. |
| 2026-07-04 | Settled predicate: job at rest with no chained dispatch; every dispatch clears it | Joins wait on Settled, not raw Job conclusions. Arrival at the Join Station settles a child instead of dispatching it; abnormal conclusions, pending questions, gate holds, held joins, and runner-death cancellations do NOT settle — humans retry or force-release. |
