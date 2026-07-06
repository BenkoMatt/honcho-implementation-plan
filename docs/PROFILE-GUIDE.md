# Profile Guide

This document explains the profile architecture used in this implementation plan, the purpose of each profile, and how each one interacts with Honcho.

---

## Why Multiple Profiles?

Hermes Agent supports **profiles** — fully isolated instances with their own:
- Sessions and conversation history
- Skills and plugins
- Config (`config.yaml`)
- Memory provider settings (`honcho.json`)
- Terminal working directory

Profiles let you run multiple specialized AI assistants that don't bleed context into each other. A `creative` profile working on design doesn't carry the `platform` profile's infrastructure debugging context. Each profile stays focused on its domain.

The trade-off: without a shared memory layer, each profile re-discovers the user from scratch. The `security` profile doesn't know the user's communication preferences that the `daily` profile already learned. **Honcho bridges this gap** — each profile maintains its own working context, but they share a user model.

---

## Profile Topology

This plan uses seven Honcho-enabled profiles plus one intentionally isolated profile:

```
                        ┌──────────────────┐
                        │  HONCHO WORKSPACE │
                        │     "hermes"      │
                        └────────┬─────────┘
                                 │
           ┌─────────┬───────────┼───────────┬─────────┐
           │         │           │           │         │
      ┌────┴───┐ ┌───┴────┐ ┌────┴───┐ ┌────┴───┐ ┌───┴────┐
      │ daily  │ │creative│ │platform│ │security│ │ webdev │
      └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
           │
      ┌────┴───┐
      │personal│
      └────────┘

           ┌──────────┐
           │   work   │  ← ISOLATED (no Honcho)
           └──────────┘
```

---

## Profile Definitions

### `daily` — General Purpose

**Purpose:** The primary, everyday profile. Handles general tasks, research, planning, and cross-domain work that doesn't belong to a specialized profile.

**Honcho role:** The most active AI peer. Accumulates the broadest picture of the user's working style, preferences, and goals. Should be the richest source of inductive conclusions about the user.

**Session strategy:** `per-directory` — accumulates context across runs within each working directory.

**AI peer name:** `daily`

---

### `creative` — Design and Media

**Purpose:** Creative work — design, photography, image generation, content creation, aesthetic decisions.

**Honcho role:** Learns the user's aesthetic preferences, design philosophy, color choices, and creative workflow patterns. These insights are valuable to other profiles (e.g., `webdev` building a site that matches the user's aesthetic).

**Session strategy:** `per-directory` — each creative project accumulates its own context.

**AI peer name:** `creative`

---

### `platform` — Infrastructure and Operations

**Purpose:** System administration, VPS management, service deployment, Hermes infrastructure, cron jobs, system-level tooling.

**Honcho role:** Learns the user's infrastructure preferences, operational patterns, security posture, and system administration style. Should share these with `security` for audit alignment.

**Session strategy:** `per-directory` — infrastructure work in `/root/.hermes` accumulates its own session context.

**AI peer name:** `platform`

---

### `security` — Auditing and Hardening

**Purpose:** Security audits, vulnerability assessment, hardening procedures, compliance checks.

**Honcho role:** Learns the user's security preferences (e.g., "prefers the more-private option"), OpSec patterns, and risk tolerance. Shares these with `platform` so infrastructure decisions align with the user's security posture.

**Session strategy:** `per-directory` — each audit area accumulates its own context.

**AI peer name:** `security`

---

### `webdev` — Web Development

**Purpose:** Frontend and backend web development, site builds, API development, deployment.

**Honcho role:** Learns the user's development preferences, framework choices, coding style, and project conventions. Shares aesthetic preferences (learned from `creative`) so web projects match the user's visual identity.

**Session strategy:** `per-directory` — each web project accumulates its own context.

**AI peer name:** `webdev`

---

### `personal` — Personal Assistant

**Purpose:** Personal tasks, scheduling, reminders, non-work logistics.

**Honcho role:** Learns the user's personal preferences, schedule patterns, and personal context. Shares with `daily` for a unified personal+work picture.

**Session strategy:** `per-directory` — personal tasks accumulate their own context.

**AI peer name:** `personal`

---

### `hermes` — Default Profile

**Purpose:** The fallback/default profile when no profile is explicitly selected. Handles unclassified tasks.

**Honcho role:** Minimal — primarily used for testing and fallback. Should inherit shared user knowledge but not be a primary contributor.

**Session strategy:** `per-session` — fresh context for ad-hoc tasks.

**AI peer name:** `hermes`

---

### `work` — ISOLATED (No Honcho)

**Purpose:** Professional/work identity that must remain completely isolated from personal and infrastructure profiles.

**Why isolated:** Some use cases require strict separation between professional identity and personal/infrastructure context. The `work` profile uses **built-in memory only** (MEMORY.md / USER.md files) with no Honcho integration, no cross-profile sharing, and no server-side user modeling.

**Configuration:**

```json
// ~/.hermes/profiles/work/honcho.json
{
  "enabled": false,
  "_comment": "Work profile is intentionally isolated from Honcho. Do not enable without explicit direction."
}
```

```yaml
# ~/.hermes/profiles/work/config.yaml
memory:
  memory_enabled: false
  user_profile_enabled: false
  provider: built-in
```

**AI peer name:** None (Honcho disabled)

---

## How Profiles Share Knowledge

### The Shared User Peer

All Honcho-enabled profiles share a single **user peer** (configured via `pinUserPeer: true`). When any AI peer learns something about the user and creates a conclusion with `observed_id = <user-peer-name>`, that conclusion is visible to every other AI peer in the workspace.

### What Gets Shared

| Type | Shared? | Example |
|------|---------|---------|
| User identity | ✅ Shared | Name, location, timezone |
| User preferences | ✅ Shared | Communication style, aesthetic preferences, security posture |
| User goals | ✅ Shared | Projects, long-term objectives |
| User working patterns | ✅ Shared | "Prefers quality over speed," "values thoroughness" |
| Profile-specific code context | ❌ Isolated | The `webdev` profile's current project files |
| Profile-specific tooling | ❌ Isolated | The `platform` profile's service configs |
| Session-specific work | ❌ Isolated | The current conversation's task progress |

### How Sharing Works (Data Flow)

```
Profile A (daily) learns: "User prefers concise responses"
    │
    ▼
honcho_conclude(peer='user', conclusion='User prefers concise responses')
    │
    ▼
Honcho creates conclusion:
    observer_id = daily
    observed_id = <user-peer-name>
    content = "User prefers concise responses"
    │
    ▼
Profile B (platform) starts new session
    │
    ▼
honcho_profile(peer='user') retrieves user peer card
    │
    ▼
honcho_search(query='communication preferences') finds the conclusion
    │
    ▼
Profile B knows: "User prefers concise responses" — without being told
```

---

## Creating a New Profile

```bash
# Create a new profile (clones config from default)
hermes profile create <name> --clone

# Sync Honcho config to the new profile
hermes honcho sync
```

`hermes honcho sync` scans all profiles, creates host blocks for any profile without one, inherits settings from the default `hermes` block, and creates the new AI peer eagerly so it exists before the first message.

---

## Per-Profile Observation Overrides

Each profile can override the observation config independently. Example: a code-focused profile where the AI peer observes the user but doesn't self-model:

```json
"hermes.coder": {
  "aiPeer": "coder",
  "observation": {
    "user": { "observeMe": true, "observeOthers": true },
    "ai":   { "observeMe": false, "observeOthers": true }
  }
}
```

**Observation toggles:**

| Toggle | Effect |
|--------|--------|
| `observeMe` | Honcho builds a representation of this peer from its own messages |
| `observeOthers` | This peer observes the other peer's messages (feeds cross-peer reasoning) |

**Presets:**

- **`directional`** (default) — all four flags on. Full mutual observation; enables cross-peer dialectic.
- **`unified`** — user `observeMe: true`, AI `observeOthers: true`, rest false. Single-observer pool.

---

## See Also

- [README.md](../README.md) — Full implementation plan
- [CONFIG-REFERENCE.md](CONFIG-REFERENCE.md) — Honcho.json templates and config options
- [DIAGNOSTIC-CHECKLIST.md](DIAGNOSTIC-CHECKLIST.md) — Troubleshooting and verification