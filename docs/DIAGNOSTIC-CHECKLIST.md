# Diagnostic Checklist

This document provides troubleshooting procedures, diagnostic commands, and verification steps for the Honcho unified memory implementation.

---

## Pre-Implementation Diagnostic

Before making any changes, capture the current state to establish a baseline.

### 1. Check Memory Provider Status

```bash
hermes memory status
```

**Expected output:**
```
Memory status
────────────────────────────────────────
  Built-in:  always active
  Provider:  honcho

  Plugin:    installed ✓
  Status:    available ✓
```

If the provider is not `honcho`, run `hermes memory setup` and select "honcho".

### 2. Check Honcho Connection

```bash
hermes honcho status
```

**Expected output:**
```
Honcho status [hermes_<profile>]
────────────────────────────────────────
  Profile:        <profile-name>
  Host:           hermes_<profile>
  Enabled:        True
  Auth:           API key (...xxxx)
  Workspace:      hermes
  Connection...   OK
```

If `Connection` is not `OK`, check:
- API key is valid in `honcho.json`
- Network connectivity to `api.honcho.dev` (or your self-hosted URL)
- Honcho service is running (if self-hosted)

### 3. Check Honcho Logs

```bash
# Honcho activity in agent log
grep -i "honcho" ~/.hermes/logs/agent.log | tail -20

# Errors related to Honcho
grep -i "honcho\|timed out\|1006\|dialectic" ~/.hermes/logs/errors.log | tail -20
```

**Look for:**
- `Honcho session ... created` — sessions are being created ✓
- `tool honcho_* completed` — tools are working ✓
- `timed out` — Honcho server latency issues
- `1006` — WebSocket disconnects (often caused by Honcho timeouts)

### 4. Query Honcho API Directly

When the CLI isn't available or you need deeper inspection, query the Honcho v3 API directly. All endpoints use POST.

```python
import json, urllib.request

# Load API key from config
with open('/root/.hermes/honcho.json') as f:
    cfg = json.load(f)
key = cfg.get('apiKey')

def post(path, body=None, timeout=15):
    data = json.dumps(body or {}).encode()
    req = urllib.request.Request(
        f'https://api.honcho.dev/v3{path}',
        data=data, method='POST'
    )
    req.add_header('Authorization', f'Bearer {key}')
    req.add_header('Content-Type', 'application/json')
    try:
        resp = urllib.request.urlopen(req, timeout=timeout)
        return json.loads(resp.read())
    except Exception as e:
        return {'error': str(e)}

# List workspaces
print(post('/workspaces/list'))

# List peers in workspace
print(post('/workspaces/hermes/peers/list'))

# List sessions
print(post('/workspaces/hermes/sessions/list'))

# List conclusions (the key diagnostic)
r = post('/workspaces/hermes/conclusions/list', {'limit': 50})
if 'items' in r:
    print(f"Total conclusions: {r.get('total', len(r['items']))}")
    for c in r['items'][:10]:
        print(f"  [{c.get('level','?')}] {c.get('observer_id','?')} → {c.get('observed_id','?')}: {c.get('content','?')[:100]}")
```

---

## Key Diagnostic Indicators

### Indicator 1: Conclusion Direction (Phase 2 Check)

After running the conclusions query above, examine the `observer_id` → `observed_id` pattern.

**Healthy (Phase 2 fixed):**
```
daily → user-peer-name: 15 conclusions
platform → user-peer-name: 8 conclusions
creative → user-peer-name: 12 conclusions
```

**Unhealthy (Phase 2 not fixed):**
```
user-peer-name → daily: 40 conclusions      ← inverted: about the AI, not the user
user-peer-name → platform: 3 conclusions    ← inverted
daily → user-peer-name: 0                     ← AI not observing user
```

### Indicator 2: Conclusion Levels

```python
r = post('/workspaces/hermes/conclusions/list', {'limit': 100})
levels = {}
for c in r['items']:
    levels[c.get('level','?')] = levels.get(c.get('level','?'), 0) + 1
print(f"Conclusion levels: {levels}")
```

**Healthy (Phase 1 fixed):**
```
Conclusion levels: {"explicit": 20, "inductive": 35}
```

**Unhealthy (Phase 1 not fixed):**
```
Conclusion levels: {"explicit": 50}    ← zero inductive conclusions
```

`explicit` conclusions are restatements of what was said. `inductive` conclusions are derived insights — the whole point of Honcho's dialectic engine.

### Indicator 3: Peer Count

```python
r = post('/workspaces/hermes/peers/list')
print(f"Total peers: {r.get('total', len(r['items']))}")
for p in r['items']:
    print(f"  {p.get('id','?')}")
```

**Expected:** One user peer + one AI peer per Honcho-enabled profile. If AI peers are missing, run `hermes honcho sync`.

---

## Common Issues and Solutions

### Issue: Zero Inductive Conclusions

**Symptom:** All conclusions are `explicit` level. The dialectic isn't producing derived insights.

**Cause:** `dialecticDepth: 1` (single pass) with `dialecticReasoningLevel: low` doesn't produce enough signal to persist inductive conclusions.

**Fix:** Apply Phase 1 — set `dialecticDepth: 2`, `dialecticReasoningLevel: medium`.

**Verify:** After 10+ turns of conversation across a few sessions, re-run the conclusions query and check for `inductive` level conclusions.

---

### Issue: Conclusions Are About the AI, Not the User

**Symptom:** Conclusions have `observer_id = user-peer-name` and `observed_id = ai-peer-name`. The pattern is inverted.

**Cause:** The agent is calling `honcho_conclude(conclusion='...')` without specifying `peer='user'`, so Honcho defaults to observing the AI peer.

**Fix:** Apply Phase 2 — ensure agents call `honcho_conclude(peer='user', conclusion='...')` when learning facts about the user. Apply Phase 4 (policy skill) to make this behavior consistent.

**Verify:** After a session where you state preferences, check that new conclusions have `observed_id = user-peer-name`.

---

### Issue: Cross-Profile Sharing Not Working

**Symptom:** Profile A learns a fact about the user, but Profile B doesn't know it in a new session.

**Cause:** Either (a) the conclusion was created with inverted direction (Phase 2 issue), (b) the dialectic hasn't processed it yet, or (c) `pinUserPeer` is not enabled so profiles have different user peers.

**Fix:**
1. Verify `pinUserPeer: true` in all host blocks
2. Verify conclusions have `observed_id = user-peer-name` (Phase 2)
3. Wait for the dialectic to process (gated by `dialecticCadence`), or manually call `honcho_conclude(peer='user', conclusion='...')`
4. Run the Phase 5 verification test

---

### Issue: Honcho Timeouts

**Symptom:** `timed out` errors in logs, WebSocket 1006 disconnects, orphan sessions.

**Cause:** Honcho's hard 30-second timeout on heavy endpoints (`conclusions/list`, `conclusions/query`, message sync) under server load.

**Mitigations:**
- Increase `dialecticCadence` (e.g., 3 instead of 2) — fewer dialectic calls
- Switch `writeFrequency` from `turn` to `async` (background writes don't block)
- Switch `recallMode` from `hybrid` to `tools` (model queries explicitly, no auto-injection)

**Note:** The light endpoints (`sessions/list`, `peers/list`) still work during heavy endpoint timeouts. If light endpoints fail too, it's a network issue, not server load.

---

### Issue: System Prompt Growing Over Time

**Symptom:** Token usage increases session-over-session when using the same directory.

**Cause:** `sessionStrategy: per-directory` with `contextTokens: null` (uncapped) allows session summaries to accumulate without bound.

**Fix:** Set `contextTokens: 1200` (Phase 3). This caps the total Honcho injection regardless of session history length.

---

### Issue: Sessions Not Accumulating Context

**Symptom:** With `per-directory` strategy, new sessions in the same directory start fresh with no accumulated context.

**Cause:** The Honcho session for that directory may have been deleted, or the directory mapping isn't working.

**Diagnose:**
```bash
hermes honcho sessions    # List known session mappings
hermes honcho map         # Map current directory to a Honcho session name
```

**Fix:** Ensure the working directory is consistent. If you run `hermes` from different paths, they map to different Honcho sessions.

---

## Post-Implementation Verification

### Phase 1 Verification: Dialectic Producing Inductive Conclusions

After applying Phase 1 changes and running 10+ turns of conversation:

```python
r = post('/workspaces/hermes/conclusions/list', {'limit': 50})
levels = {}
for c in r['items']:
    levels[c.get('level','?')] = levels.get(c.get('level','?'), 0) + 1
print(f"Levels: {levels}")
```

**Pass:** `inductive` count > 0
**Fail:** `inductive` count = 0 (dialectic still not producing derived insights — check `dialecticDepth` and `dialecticReasoningLevel` are actually set)

### Phase 2 Verification: Conclusions About the User

After a session where you state preferences:

```python
r = post('/workspaces/hermes/conclusions/list', {'limit': 30})
ai_peers = ['daily', 'platform', 'creative', 'webdev', 'security', 'personal']
for ai in ai_peers:
    count = sum(1 for c in r['items'] if c.get('observer_id') == ai and c.get('observed_id') == 'your-user-peer-name')
    print(f"  {ai} → user: {count}")
```

**Pass:** At least one AI peer has `count > 0`
**Fail:** All AI peers have `count = 0` (conclusions are still inverted — apply Phase 4 policy skill)

### Phase 3 Verification: Context Accumulation

1. Run a `hermes` session in a specific directory
2. Have a conversation (5+ turns)
3. Exit and start a new `hermes` session in the **same directory**
4. Ask "What do you remember from our last conversation?"

**Pass:** The AI references context from the previous session
**Fail:** The AI starts completely fresh (check `sessionStrategy` is `per-directory` and the directory mapping is consistent)

### Phase 5 Verification: End-to-End Cross-Profile Sharing

This is the definitive test:

1. **Store:** In Profile A, state something specific and verifiable:
   ```
   My favorite hobby is woodworking.
   ```
   Wait for the dialectic to process it (2-3 turns), or manually call:
   ```
   honcho_conclude(peer='user', conclusion='User's favorite hobby is woodworking')
   ```

2. **Recall:** Start a **new session** in Profile B (different profile). Ask:
   ```
   What do you know about my hobbies?
   ```

3. **Verify:** Profile B should mention woodworking without being told.

**Pass:** Profile B knows the fact learned by Profile A
**Fail:** Profile B has no knowledge (check `pinUserPeer`, conclusion direction, and workspace sharing)

---

## Direct API Query Reference

When the CLI is unavailable, use Python's `urllib.request` to query the Honcho v3 API directly. All endpoints use POST.

### Prerequisites

```python
import json, urllib.request

with open('/root/.hermes/honcho.json') as f:
    cfg = json.load(f)
key = cfg.get('apiKey')

def post(path, body=None, timeout=15):
    data = json.dumps(body or {}).encode()
    req = urllib.request.Request(
        f'https://api.honcho.dev/v3{path}',
        data=data, method='POST'
    )
    req.add_header('Authorization', f'Bearer {key}')
    req.add_header('Content-Type', 'application/json')
    try:
        resp = urllib.request.urlopen(req, timeout=timeout)
        return json.loads(resp.read())
    except Exception as e:
        return {'error': str(e)}
```

### Key Endpoints

| Endpoint | Speed | Purpose |
|----------|-------|---------|
| `POST /workspaces/list` | Fast (<1s) | List all workspaces |
| `POST /workspaces/hermes/peers/list` | Fast (<1s) | List all peers in workspace |
| `POST /workspaces/hermes/sessions/list` | Fast (<1s) | List all sessions |
| `POST /workspaces/hermes/conclusions/list` | Variable | List conclusions (may time out under load) |
| `POST /workspaces/hermes/peers/<peer>/representation` | Fast | Get a peer's representation (observations) |
| `POST /workspaces/hermes/peers/<peer>/chat` | Variable | Dialectic query (LLM-synthesized answer) |

### Timeout Patterns

| Endpoint | Typical speed | Notes |
|----------|--------------|-------|
| `sessions/list` | < 1s | Fast — simple DB read |
| `peers/list` | < 1s | Fast — simple DB read |
| `conclusions/list` | Variable | Heavy — may time out at 30s under load |
| `conclusions/query` | Variable | Heavy — dialectic operations are the most expensive |
| `peers/<peer>/chat` | 3-10s | Dialectic synthesis — LLM call |

When heavy endpoints time out but light ones still work, it's a **server-side latency** signal, not a network connectivity problem.

---

## Cleanup Procedures

### Deleting Honcho Sessions

Honcho sessions are separate from Hermes `state.db`. Deleting a `state.db` row does NOT delete its Honcho counterpart.

```python
# List sessions to find the one to delete
r = post('/workspaces/hermes/sessions/list')
for s in r['items']:
    print(s.get('id'), s.get('created_at'))
```

Use the Honcho dashboard at [app.honcho.dev](https://app.honcho.dev) for bulk session cleanup, or query the v3 API directly.

### Deleting Conclusions (PII Removal)

```python
# Delete a specific conclusion by ID
# (Use honcho_conclude tool with delete_id parameter, or the API directly)
```

**Note:** Honcho self-heals incorrect conclusions over time. Deletion is primarily for PII removal — you don't need to delete incorrect conclusions manually.

---

## See Also

- [README.md](../README.md) — Full implementation plan
- [PROFILE-GUIDE.md](PROFILE-GUIDE.md) — Profile definitions and purposes
- [CONFIG-REFERENCE.md](CONFIG-REFERENCE.md) — Configuration templates and reference