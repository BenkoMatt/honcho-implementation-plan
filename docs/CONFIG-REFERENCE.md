# Configuration Reference

This document provides sanitized `honcho.json` templates, the full configuration reference, and the exact changes prescribed by each phase of the implementation plan.

---

## Config File Locations

Honcho config is resolved in this order (first match wins):

1. `$HERMES_HOME/honcho.json` — profile-local (highest priority)
2. `~/.hermes/honcho.json` — global Hermes config
3. `~/.honcho/config.json` — global Honcho config

For multi-profile setups, the global `~/.hermes/honcho.json` is typically used with a `hosts` block per profile.

---

## Minimal Cloud Configuration

```json
{
  "apiKey": "your-api-key-from-app.honcho.dev",
  "hosts": {
    "hermes": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "hermes",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    }
  }
}
```

---

## Minimal Self-Hosted Configuration

```json
{
  "baseUrl": "http://localhost:8000",
  "hosts": {
    "hermes": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "hermes",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    }
  }
}
```

For authenticated self-hosted servers, add a local JWT/bearer token:

```json
{
  "baseUrl": "http://localhost:8000",
  "hosts": {
    "hermes": {
      "enabled": true,
      "apiKey": "your-local-jwt-token",
      ...
    }
  }
}
```

---

## Multi-Profile Configuration (Recommended)

This is the full configuration for a multi-profile setup with all phases applied. Each profile gets its own `hosts` block with its own `aiPeer`:

```json
{
  "apiKey": "your-api-key-from-app.honcho.dev",
  "environment": "production",
  "peerName": "your-user-peer-name",
  "dialecticCadence": 2,
  "contextCadence": 1,
  "hosts": {
    "hermes": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "hermes",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-session",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_daily": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "daily",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_creative": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "creative",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_platform": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "platform",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_security": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "security",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_webdev": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "webdev",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    },
    "hermes_personal": {
      "enabled": true,
      "workspace": "hermes",
      "aiPeer": "personal",
      "peerName": "your-user-peer-name",
      "pinUserPeer": true,
      "recallMode": "hybrid",
      "writeFrequency": "async",
      "sessionStrategy": "per-directory",
      "observationMode": "directional",
      "dialecticCadence": 2,
      "dialecticDepth": 2,
      "dialecticReasoningLevel": "medium",
      "contextCadence": 1,
      "contextTokens": 1200,
      "saveMessages": true
    }
  }
}
```

---

## Isolated Profile Configuration (No Honcho)

For profiles that must remain completely disconnected from Honcho:

```json
// ~/.hermes/profiles/<isolated-profile>/honcho.json
{
  "enabled": false,
  "_comment": "This profile is intentionally isolated from Honcho. Do not enable without explicit direction."
}
```

```yaml
# ~/.hermes/profiles/<isolated-profile>/config.yaml
memory:
  memory_enabled: false
  user_profile_enabled: false
  provider: built-in
  memory_char_limit: 2200
  user_char_limit: 1375
  write_approval: false
```

---

## Full Configuration Reference

| Key | Default | Phase | Description |
|-----|---------|-------|-------------|
| `apiKey` | — | — | API key from [app.honcho.dev](https://app.honcho.dev/) |
| `baseUrl` | — | — | Base URL for self-hosted Honcho |
| `environment` | `production` | — | Honcho environment (`production` or `development`) |
| `peerName` | — | — | User peer identity (shared across all profiles via `pinUserPeer`) |
| `aiPeer` | host key | — | AI peer identity (one per profile) |
| `workspace` | host key | — | Shared workspace ID |
| `pinUserPeer` | `false` | — | When `true`, all gateway/platform users collapse to `peerName` — ensures one shared user identity |
| **Dialectic knobs** | | | |
| `dialecticDepth` | `1` | **Phase 1 → 2** | Number of `.chat()` passes per dialectic invocation. 1 = single pass, 2 = pass + self-audit, 3 = pass + audit + reconciliation. Clamped 1–3 |
| `dialecticReasoningLevel` | `low` | **Phase 1 → medium** | Base reasoning level: `minimal`, `low`, `medium`, `high`, `max` |
| `dialecticCadence` | `2` | — | Min turns between dialectic LLM calls. Recommended 1–5. Only applies to `hybrid`/`context` modes |
| `dialecticDepthLevels` | `null` | — | Optional array of reasoning levels per pass, e.g. `["minimal", "low", "medium"]`. Overrides proportional defaults |
| `dialecticDynamic` | `true` | — | When `true`, model can override reasoning level per-call via tool param |
| `dialecticMaxChars` | `600` | — | Max chars of dialectic result injected into system prompt |
| `dialecticMaxInputChars` | `10000` | — | Max chars for dialectic query input to `peer.chat()` |
| **Context knobs** | | | |
| `contextCadence` | `1` | **Phase 1 → 1** | Min turns between `context()` API calls (base layer refresh) |
| `contextTokens` | `null` (uncapped) | **Phase 3 → 1200** | Token budget for auto-injected context per turn. Truncates at word boundaries |
| **Recall knobs** | | | |
| `recallMode` | `hybrid` | — | `hybrid` (auto-inject + tools), `context` (inject only), `tools` (tools only) |
| `writeFrequency` | `async` | — | When to flush messages: `async` (background), `turn` (sync), `session` (batch on end), or integer N |
| `saveMessages` | `true` | — | Whether to persist messages to Honcho API |
| **Session knobs** | | | |
| `sessionStrategy` | `per-directory` | **Phase 3 → per-directory** | `per-directory`, `per-repo`, `per-session`, `global` |
| **Observation knobs** | | | |
| `observationMode` | `directional` | — | `directional` (all on) or `unified` (shared pool) |
| `observation` | — | — | Object with granular per-peer toggles (see below) |
| **Message knobs** | | | |
| `messageMaxChars` | `25000` | — | Max chars per message sent via `add_messages()`. Chunked if exceeded |
| **Gateway-only knobs** | | | |
| `userPeerAliases` | `{}` | — | Map of runtime IDs to peers (`{"7654321": "alice"}`). Many-to-one |
| `runtimePeerPrefix` | `""` | — | Namespaces unknown runtime IDs (`telegram_7654321`) when no alias matches |

---

## Per-Peer Observation Overrides

For granular control over what each peer observes:

```json
"hermes_platform": {
  "aiPeer": "platform",
  "observation": {
    "user": { "observeMe": true, "observeOthers": true },
    "ai":   { "observeMe": true, "observeOthers": true }
  }
}
```

| Toggle | Location | Effect |
|--------|----------|--------|
| `user.observeMe` | user peer | Honcho builds a representation of the user from user messages |
| `user.observeOthers` | user peer | The user peer observes AI messages (feeds user→AI reasoning) |
| `ai.observeMe` | AI peer | Honcho builds a representation of the AI from AI messages |
| `ai.observeOthers` | AI peer | The AI peer observes user messages (feeds AI→user reasoning) |

**Presets via `observationMode`:**

- **`directional`** (default) — all four flags on. Full mutual observation; enables cross-peer dialectic.
- **`unified`** — user `observeMe: true`, AI `observeOthers: true`, rest false. Single-observer pool; AI models the user but not itself.

---

## Phase-by-Phase Change Summary

### Phase 1 Changes (Dialectic Tuning)

| Setting | Before | After | Rationale |
|---------|--------|-------|-----------|
| `dialecticDepth` | `1` | `2` | Self-audit pass produces inductive conclusions instead of surface restatements |
| `dialecticReasoningLevel` | `low` | `medium` | Deeper reasoning derives insights from patterns, not just echoes explicit statements |
| `contextCadence` | `2` | `1` | AI always has the latest user model — base context refreshes every turn |

### Phase 2 Changes (Conclusion Direction)

No config changes. This is a behavioral fix — agents must call `honcho_conclude(peer='user', conclusion='...')` when learning facts about the user, so `observed_id` is the user peer (shareable) rather than the AI peer (isolated).

### Phase 3 Changes (Session Strategy)

| Setting | Before | After | Rationale |
|---------|--------|-------|-----------|
| `sessionStrategy` | `per-session` | `per-directory` | Context accumulates across runs within each project area |
| `contextTokens` | `null` (uncapped) | `1200` | Hard cap prevents session history from inflating the system prompt over time |

### Phase 4 Changes (Policy Skill)

No `honcho.json` changes. A skill document is created that loads into every profile's system prompt, encoding the rules for when to call `honcho_conclude(peer='user', ...)` vs `honcho_conclude(peer='ai', ...)`.

### Phase 5 Changes (Verification)

No config changes. This is a testing procedure.

---

## Applying Changes

```bash
# View current config
hermes config edit

# Check Honcho status
hermes memory status
hermes honcho status

# After editing honcho.json, sync to all profiles
hermes honcho sync

# Changes take effect on new sessions (/reset in chat, or restart Hermes)
```

**Important:** Config changes require a new session to take effect. They do not apply mid-conversation (this preserves prompt caching and prevents context instability).

---

## See Also

- [README.md](../README.md) — Full implementation plan
- [PROFILE-GUIDE.md](PROFILE-GUIDE.md) — Profile definitions and purposes
- [DIAGNOSTIC-CHECKLIST.md](DIAGNOSTIC-CHECKLIST.md) — Troubleshooting and verification
- [Honcho docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/honcho) — Official Hermes-Honcho documentation
- [Honcho integration guide](https://honcho.dev/docs/v3/guides/integrations/hermes) — Honcho's own Hermes integration docs