---
name: quantum-smart-swarm
description: "Quantum Smart Swarm (QSS) — the organizational-design layer for very large agent swarms. Built on quantum-learning and CE-FDE, it structures and governs up to 400 delegated agents as a coherent organization — divisions, squads, and workers under a single coordinator — so a swarm that large stays fast and accountable instead of collapsing into O(N²) chaos. Its insight: at 400 agents the bottleneck is coordination, not headcount, so QSS spends its design on hierarchy, a context-budget ledger, communication discipline, consensus, failure isolation, and convergence — then reports what actually ran."
---

# Quantum Smart Swarm (QSS)
## Structure and govern 400 agents like an organization, not a mob

> Built on **quantum-learning** (the swarm + verified-memory pattern) and **CE-FDE** (the
> context-budget ledger and the four-tier memory substrate). QSS is the layer that makes a
> *very large* swarm actually work. Anyone can spawn 400 agents. The problem is that 400
> uncoordinated agents are slower and worse than 20 good ones: they duplicate work, flood each
> other with messages, bleed context, and fail in cascades. QSS solves the organization problem —
> it gives 400 agents an org chart, a budget, a chain of command, and a way to converge.

The deliverable isn't "400 agents ran." It's a **structured, governed swarm** that decomposes a
large problem across a hierarchy, keeps every agent's context clean, routes communication through a
chain of command instead of a mesh, reaches consensus on conflicts, isolates failures, and
converges to one verified result — with an honest report of what actually executed.

---

## The core insight: at scale, coordination is the whole game

Three things break when a swarm gets large, and QSS is built around fixing each:

1. **Communication explodes.** 400 agents talking peer-to-peer is ~80,000 possible channels —
   nothing coordinates, everything floods. → QSS routes communication through a **hierarchy**:
   agents talk to their squad lead, leads to their division, divisions to the coordinator. O(N²)
   becomes O(N).
2. **Context bleeds and rots.** Dump 400 agents' outputs into one window and the coordinator
   drowns; share raw context across agents and each one slows. → QSS enforces **context firewalls**
   (every agent returns a small structured result, never raw work) and a **budget ledger** (one
   unit = one delegated window; 400-unit ceiling) straight from CE-FDE.
3. **Failures cascade.** One bad agent poisoning shared state can take down the swarm. → QSS
   **isolates failures** at the squad boundary and uses **consensus** so no single agent's output
   becomes truth unchallenged.

**The governing rule: size the swarm to the number that won't bottleneck — never to 400.** 400 is
the hard *ceiling* and the org design that stays coherent up to it, not a target. The right number
is the smallest swarm that covers the work with headroom, and it's capped by three real limits,
whichever bites first:

- **Platform concurrency** — only a handful of agents actually run at once. Spawning far more than
  that doesn't go faster; it forms a queue. The effective working width is the concurrency limit,
  and more agents than the problem needs just add coordination overhead on top of that queue.
- **Decomposability** — a problem only splits into so many genuinely independent pieces. Past that,
  extra agents duplicate work or wait on each other (Amdahl's law: the serial part caps the gain).
- **Coordination overhead** — every agent added costs spawn, communication, and convergence time.
  Beyond the point where that overhead exceeds the parallel speedup, each new agent makes the swarm
  *slower*. QSS stops there.

So QSS picks the count at the knee of the curve — enough to saturate concurrency and cover the
decomposition, not one more — and only climbs toward the ceiling when the problem genuinely is that
big *and* throughput still improves. When a task needs twenty, it runs twenty. The hierarchy below
is how it stays organized *if* the problem scales; it is sized to the work, never inflated to fill a
quota.

---

## The organization: 400 agents in a 4-tier hierarchy

QSS structures the swarm like a company, because org design is a solved problem for coordinating
many workers and the same principles apply. Full structure and the division roster are in
`references/org-structure.md`.

```
                          ┌─────────────────────────┐
  TIER 0   COORDINATOR    │  THE COORDINATOR (Queen) │   1 agent
           (Queen)        │  owns the goal, the      │
                          │  budget, and convergence │
                          └────────────┬────────────┘
                                       │  (talks only to division heads)
            ┌──────────────┬───────────┼───────────┬──────────────┐
  TIER 1    │ DIVISION     │ DIVISION  │ DIVISION  │  … up to ~8   │   ~8 division heads
  DIVISIONS │ HEAD         │ HEAD      │ HEAD      │  divisions    │
            └──────┬───────┴─────┬─────┴─────┬─────┴──────────────┘
                   │             │           │  (each talks only to its squad leads)
         ┌─────────┼───────┐     │           │
  TIER 2 │ SQUAD   │ SQUAD │   squads…      squads…                  ~40 squad leads
  SQUADS │ LEAD    │ LEAD  │   (each lead runs ~8–10 workers)
         └────┬────┴───┬───┘
              │        │  (workers report only to their squad lead)
  TIER 3   [w][w][w] [w][w][w]  … ~350 worker agents                 ~350 workers
  WORKERS   the agents that actually do the task
```

- **Tier 0 — Coordinator (1):** owns the goal contract, allocates the budget across divisions,
  runs final convergence. Never does task work; governs. (quantum-learning's "Queen".)
- **Tier 1 — Divisions (~8):** each owns a major sub-problem and a budget slice; decomposes it into
  squads. A division is a *context firewall* — its internals never reach the coordinator, only its
  distilled result.
- **Tier 2 — Squads (~40):** each squad lead runs ~8–10 workers on one coherent chunk, verifies
  their output, and returns one structured result upward. Squads are the *failure-isolation* unit.
- **Tier 3 — Workers (~350):** the agents doing the actual research, generation, analysis, or
  checking. Each returns a small structured result, never raw work.

The math: 1 + 8 + 40 + ~350 ≈ 400. Span of control stays ~8–10 at every tier — the number a single
coordinator can actually track — which is exactly why the hierarchy exists.

---

## The budget ledger (from CE-FDE) — 400 units

One unit = one delegated context window. Ceiling **400 per swarm build**, allocated top-down and
spent bottom-up. The ledger is what prevents "spawn everything" — every tier must justify its slice.

| Tier | Typical budget | Governs |
|---|---|---|
| Coordinator | 1 | Goal, allocation, convergence |
| Divisions | ~8 | One per major sub-problem |
| Squad leads | ~40 | Decompose + verify a chunk |
| Workers | ~350 | The actual task work |
| Reserve | held back | Correction passes, failure recovery, escalation |

**Real concurrency is capped by the platform** (usually a handful of parallel agents), and that cap
— not the 400 ceiling — is what sets the no-bottleneck width. The ledger governs *total delegated
work across the build*, not simultaneous execution: its job is to force "is this worth a whole
context window?" before spawning, and to keep the whole thing accountable. Allocate only as many
units as the work genuinely divides into; unspent ceiling is a feature, not waste. Always hold a
reserve: a swarm with no slack can't recover from a failed squad. Report **units actually consumed**
— never a fabricated 400.

---

## The coordination loop

QSS inherits CE-FDE's contract discipline — **define DONE first, then loop** — and scales it across
the hierarchy. Mechanics (communication protocol, consensus, firewalls, failure handling) are in
`references/coordination.md`; running it (spawn discipline, monitoring, convergence) is in
`references/swarm-ops.md`.

```
PHASE 0 — CONTRACT & RIGHT-SIZE
  Define DONE as measurable gates. Then SIZE THE SWARM to the no-bottleneck
  number: count the genuinely independent pieces the work splits into, cap that
  by the platform's parallel-agent limit, and stop where added agents stop
  improving throughput. That count — not 400 — sets how many tiers you even need
  (a 20-agent job needs squads, not divisions). Allocate budget top-down to fit.
  Confirm the size with the human before spawning.

PHASE 1 — DECOMPOSE (top-down)
  Coordinator → divisions (major sub-problems) → squads (coherent chunks) →
  worker assignments. Mutually exclusive, collectively exhaustive at every split,
  so 400 agents never duplicate each other's work. → references/org-structure.md

PHASE 2 — EXECUTE (bottom-up, in waves)
  Spawn in controlled waves within the platform's concurrency limit, not all at
  once. Each worker returns a small structured result through its squad lead.
  Context firewalls hold at every tier. → references/swarm-ops.md

PHASE 3 — VERIFY & CONVERGE (bottom-up)
  Squad leads verify workers; divisions reconcile squads; coordinator runs
  consensus on cross-division conflicts. No single agent's output becomes truth
  unchallenged. → references/coordination.md

PHASE 4 — SYNTHESIZE
  Collapse the division results into one coherent deliverable. Write durable
  findings to the CE-FDE / quantum-learning memory substrate so the next swarm
  starts from what this one learned.

PHASE 5 — REPORT
  What ran (actual units per tier), what each division produced, where consensus
  resolved conflicts, what failed and how it was contained, and the result.
```

---

## Modes

| Mode | Trigger | What it does |
|---|---|---|
| **DESIGN** | "how should I structure N agents for X" | Produces the org chart + budget + decomposition — no execution |
| **RUN** | "run the swarm on X", "orchestrate this across agents" | Full loop: decompose → execute in waves → converge → report |
| **SCALE** | "this is too big / too slow, add agents" | Re-sizes an existing swarm, re-balances divisions and budget |
| **AUDIT** | "why is my swarm slow / duplicating / failing" | Diagnoses a swarm against the three failure modes; prescribes fixes |

DESIGN before RUN on anything large — getting the structure right before spawning 400 agents is the
difference between a result and a mess. The three failure modes in AUDIT (communication explosion,
context bleed, cascade failure) are the checklist.

---

## Routing — what QSS is and isn't

- **The work the swarm does** routes to the right skill per task: a research swarm uses
  **quantum-learning**; a security swarm, **magnus**; a build swarm, the build skills. QSS is the
  *organization layer* — it structures and governs the swarm; the domain skills are what the
  workers run.
- **A small, simple task** → don't build a 400-agent org for it. QSS says so and either runs a lean
  swarm or hands back to a single agent. Structure is a cost; it only pays off at scale.
- **Memory of what the swarm learned** → the CE-FDE / quantum-learning substrate; QSS writes results
  there so swarms compound instead of starting cold.

---

## Reference Files

- `references/org-structure.md` — the 4-tier hierarchy, division roster, decomposition discipline, span-of-control math
- `references/coordination.md` — communication protocol, consensus, context firewalls, failure isolation, the budget ledger
- `references/swarm-ops.md` — spawn-in-waves discipline, monitoring, convergence, honest reporting

> Load a reference only when that phase is active.

---

## Design Philosophy

> A swarm is not powerful because it is large. It is powerful when it is *organized* — when 400
> agents behave like one coherent mind instead of 400 arguing ones. Every civilization that
> coordinates many people solved the same problem the same way: hierarchy, clear division of labor,
> a chain of command, and a way to resolve disputes. Quantum Smart Swarm brings that discipline to
> agents. It spends its intelligence not on spawning more, but on structuring what it spawns — so
> the swarm scales cleanly, fails safely, converges honestly, and gets smarter every run. The
> headcount is the easy part. The org chart is the product.

> **Version**: v1.0.0 · **Built on**: quantum-learning + CE-FDE · **Ceiling**: 400 delegated agents
