# Honcho Unified Memory Implementation Plan

A public, reference implementation guide for deploying **Honcho** (by [Plastic Labs](https://github.com/plastic-labs/honcho)) as a cross-profile memory layer for **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**.

This repository documents a complete, phase-by-phase plan to transform Honcho from a passive memory store into an active, cross-profile user-modeling system — where each Hermes profile maintains its own working context while sharing durable knowledge about the user across all profiles.

---

## What This Solves

Hermes Agent supports multiple **profiles** — isolated instances with their own sessions, skills, configs, and memory. A power user might have a `daily` profile for general work, a `creative` profile for design, a `platform` profile for infrastructure, a `security` profile for auditing, and so on.

The challenge: **each profile starts fresh**. The `creative` profile doesn't know what the `platform` profile learned about the user's preferences. The `daily` profile doesn't know the user's aesthetic preferences that the `creative` profile discovered. Every profile re-discovers the user from scratch.

Honcho solves this by maintaining a **server-side user model** that all profiles share. Each profile (an "AI peer") observes the user independently, derives insights, and writes them back to a shared workspace. When another profile starts a session, it inherits the accumulated knowledge from all other profiles.

**The problem:** out of the box, Honcho's dialectic engine runs at minimal depth, producing zero inductive conclusions and failing to share knowledge across profiles. This plan fixes that.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        HONCHO WORKSPACE                          │
│                     (shared, server-side)                        │
│                                                                  │
│  ┌──────────┐   Observes    ┌──────────────────────────┐        │
│  │  User    │ ────────────▶ │   AI Peers (per profile) │        │
│  │  Peer    │ ◀──────────── │                          │        │
│  │ (shared)│  Conclusions  │  daily · creative ·       │        │
│  └──────────┘   about user  │  platform · security ·   │        │
│       ▲                     │  webdev · personal ·      │        │
│       │                     │  work (isolated)          │        │
│       │                     └──────────────────────────┘        │
│       │                              │                           │
│       │     Conclusions pool         │                           │
│       └──────────────────────────────┘                           │
│              (all AI peers → user peer)                          │
└─────────────────────────────────────────────────────────────────┘
         │                │                │              │
         ▼                ▼                ▼              ▼
   ┌──────────┐    ┌──────────┐     ┌──────────┐    ┌──────────┐
   │  daily   │    │ creative │     │ platform │    │ security │
   │ profile  │    │ profile  │     │ profile  │    │ profile  │
   │ (CLI)    │    │ (CLI)    │     │ (CLI)    │    │ (CLI)    │
   └──────────┘    └──────────┘     └──────────┘    └──────────┘
```

See [`docs/architecture-diagram.html`](docs/architecture-diagram.html) for the full interactive visual.

---

## The Five Phases

### Phase 1 — Dialectic Tuning

**Goal:** Make Honcho's reasoning engine actually produce shareable insights.

**The problem:** The dialectic runs at depth 1 (single pass) with low reasoning. A single shallow pass rarely produces enough signal to persist an inductive conclusion. Result: zero inductive conclusions, no cross-profile knowledge sharing.

**The fix:** Three orthogonal config knobs:

| Setting | From | To | What it does |
|---------|------|----|-------------|
| `dialecticDepth` | `1` | `2` | Adds a self-audit pass. The dialectic identifies gaps in its initial assessment and synthesizes evidence from recent sessions before persisting |
| `dialecticReasoningLevel` | `low` | `medium` | Deeper reasoning produces inductive insights ("the user values thoroughness") instead of just echoing explicit statements ("the user said X") |
| `contextCadence` | `2` | `1` | Base context (peer card, representation, summary) refreshes every turn — the AI always has the latest user model |

**Token cost:** Negligible on the agent's LLM provider. Honcho's dialectic injection is hard-capped at `dialecticMaxChars` (600 chars ≈ 150 tokens). The cost increase is on Honcho's side (~2x dialectic LLM calls per cycle).

**File:** `~/.hermes/honcho.json` (global) or `~/.hermes/profiles/<name>/honcho.json` (profile-local)

---

### Phase 2 — Fix Conclusion Direction

**Goal:** Ensure conclusions are about the user (shareable), not about the AI peer (isolated).

**The problem:** When an AI peer learns "the user likes golf," it should create a conclusion where:
- `observer_id` = the AI peer (e.g., `daily`)
- `observed_id` = the user peer (e.g., `father-matt`)

But out of the box, conclusions are often created with inverted mapping:
- `observer_id` = the user peer
- `observed_id` = the AI peer

This means the conclusion says "daily is aware that the user likes golf" instead of "the user likes golf." Only the second form is useful for cross-profile sharing — when another profile queries "what do we know about the user?", it needs conclusions *about* the user, observed by various AI peers.

**The fix:** Explicitly call `honcho_conclude(peer='user', conclusion='...')` when learning facts about the user. The `peer` parameter controls which peer is the *observed* subject.

**Token cost:** Zero. This is a metadata fix, not an LLM operation.

---

### Phase 3 — Session Strategy Tuning

**Goal:** Let each project area accumulate knowledge across runs instead of starting fresh every time.

**The problem:** With `sessionStrategy: per-session`, every Hermes invocation creates a fresh Honcho session. The dialectic starts cold each time — no accumulated context, no deepening user model.

**The fix:**

| Setting | From | To | What it does |
|---------|------|----|-------------|
| `sessionStrategy` | `per-session` | `per-directory` | One Honcho session per working directory — context accumulates across runs within each project area |
| `contextTokens` | `null` (uncapped) | `1200` | Hard cap on Honcho context injection size — prevents session history from inflating the system prompt over time |

**Why `per-directory` and not `global`:** `per-directory` preserves "profiles in their own worlds" — each project area has its own session. The user peer is still shared globally via `pinUserPeer: true`, so conclusions about the user flow to all profiles regardless of session strategy.

**Token cost:** Low with the `contextTokens` cap. Without the cap, accumulated session summaries could slowly inflate the system prompt. The cap prevents that.

---

### Phase 4 — Unified Memory Policy Skill

**Goal:** Ensure every profile uses Honcho consistently so the fixes don't regress.

**The problem:** Without a documented policy, agents guess when to call `honcho_conclude(peer='user', ...)` vs `honcho_conclude(peer='ai', ...)`. The Phase 2 fix regresses every time an agent forgets which peer to observe.

**The fix:** Create a skill document that loads into every profile's system prompt, encoding:

- **What gets shared (user-facing):** identity, preferences, goals, communication style, working patterns
- **What stays isolated (profile-facing):** project-specific code context, profile-specific tooling, session-specific work
- **When to call `honcho_conclude(peer='user', ...)`:** when learning a durable fact about the user
- **When to call `honcho_conclude(peer='ai', ...)`:** when learning about your own role or capabilities
- **Verification procedures:** how to confirm cross-profile sharing is working

**Token cost:** ~500-1,000 tokens per turn (the skill content in the system prompt). This is the ongoing cost of consistent behavior.

---

### Phase 5 — Verification Test

**Goal:** Prove the system works end-to-end.

**The test:**

1. Open a session in Profile A and state something specific (e.g., "My favorite hobby is woodworking")
2. Wait for the dialectic to process it, or manually call `honcho_conclude(peer='user', conclusion='...')`
3. Open a **new** session in Profile B (different profile, different session)
4. Ask "What do you know about my hobbies?"
5. If Profile B mentions the fact learned by Profile A — without being told — cross-profile sharing is confirmed

**Why it matters:** Everything else is theory until this test passes. This is the empirical proof that the system works as intended.

---

## File Structure

```
honcho-implementation-plan/
├── README.md                          ← This file — the full plan
├── docs/
│   ├── PROFILE-GUIDE.md              ← What each profile is for and its Honcho role
│   ├── CONFIG-REFERENCE.md            ← Sanitized honcho.json templates and all config options
│   ├── DIAGNOSTIC-CHECKLIST.md        ← Troubleshooting and verification procedures
│   └── architecture-diagram.html      ← Visual architecture diagram (dark-themed SVG)
└── LICENSE                           ← MIT
```

---

## Prerequisites

- [Hermes Agent](https://github.com/NousResearch/hermes-agent) installed and configured
- [Honcho](https://github.com/plastic-labs/honcho) account (cloud at [app.honcho.dev](https://app.honcho.dev) or self-hosted)
- Multiple Hermes profiles configured (see `docs/PROFILE-GUIDE.md`)
- Honcho selected as the active memory provider (`hermes memory setup` → select "honcho")

---

## Key Concepts

### Peers, Workspaces, and Sessions

- **Workspace** — the shared environment. All AI peers in a workspace see the same user identity.
- **User peer** (`peerName`) — the human. Shared across all AI peers in the workspace via `pinUserPeer: true`.
- **AI peer** (`aiPeer`) — one per Hermes profile. Each builds an independent representation from its own observations.
- **Session** — a conversation scoped within a workspace. Strategy controls how sessions map to your work.

### The Honcho Loop: Store → Reason → Query → Inject

1. **Store** — Messages sync to Honcho after each turn
2. **Reason** — The Deriver processes messages and produces Conclusions (derived insights)
3. **Query** — On each turn, Honcho is queried for relevant context
4. **Inject** — Results inject into the system prompt before the LLM generates a response

### Two-Layer Context Injection

1. **Base context** — session summary, user representation, user peer card, AI self-representation, AI identity card. Refreshed on `contextCadence`. The *"who is this user"* layer.
2. **Dialectic supplement** — LLM-synthesized reasoning about the user's current state. Refreshed on `dialecticCadence`. The *"what matters right now"* layer.

---

## Cost Considerations

If your LLM provider **does not support prompt caching** (e.g., Ollama Cloud), every API call re-bills the full context — system prompt + conversation history + tool results. In that environment:

- Honcho's injection adds ~825-945 tokens/turn to the system prompt
- The Phase 1 dialectic tuning adds ~0-50 tokens/turn (injection is hard-capped at 600 chars)
- The Phase 4 policy skill adds ~500-1,000 tokens/turn (skill content in system prompt)
- The dominant cost is **conversation history re-billing**, not Honcho overhead

**Mitigations for non-caching providers:**
- Cap `context_length` to 131072 in Hermes config
- Lower `compression.threshold` to 0.25 (trigger compression sooner)
- Disable unused toolsets
- Start fresh sessions more often
- Consider switching to a caching provider (DeepSeek, OpenRouter with caching models)

---

## License

MIT — see [LICENSE](LICENSE).

## Acknowledgments

- [Honcho](https://github.com/plastic-labs/honcho) by [Plastic Labs](https://github.com/plastic-labs) — the memory backend this plan configures
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) by [Nous Research](https://nousresearch.com/) — the agent framework this plan targets