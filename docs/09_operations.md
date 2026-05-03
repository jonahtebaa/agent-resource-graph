# 09 — Operations & Common Tasks

Quick reference for routine ARG operations.

## "Can Agent do X right now?"

```bash
arg list capabilities                       # browse cap-ids
arg resolve cap.<area>.<action>             # JSON verdict
arg resolve cap.<area>.<action> | jq '.state, .blocking, .required_actions'
```

If verdict is `yes-after-probe`, run the listed probes. If `yes-after-approval`, ask Owner. If `no`, fix the red dep. If `blocked-by-policy`, the rule explanation is in `blocking`.

## Add a new capability

```bash
cat <<JSON | arg add capabilities --json -
{
  "id": "cap.<area>.<action>",
  "name": "Human-readable name",
  "requires": {"resources": ["acc.agent.foo", "key.foo_token"], "tools": ["skill.foo"]},
  "side_effects": ["writes-external"],
  "risk_level": "medium",
  "cost_class": "free",
  "idempotency": "non-idempotent",
  "approval_required": false,
  "freshness_budget_hours": 24
}
JSON
arg validate
arg render-views
arg resolve cap.<area>.<action>
```

## Add a new atom (account / key / host / channel / etc.)

```bash
cat <<JSON | arg add accounts --json -
{
  "id": "acc.agent.<platform>",
  "name": "Agent's <Platform>",
  "platform": "<platform>",
  "identity": "<handle/id>",
  "where_secret": "$ENV_FILE <ENV_VAR_NAME>",
  "freshness_budget_hours": 24,
  "critical": true,
  "probe": {"command": "$AGENT_ROOT/scripts/probes/<platform>.sh", "timeout_sec": 10}
}
JSON
arg validate
```

## Wire a new probe script

```bash
cat > $AGENT_ROOT/scripts/probes/<name>.sh <<'EOF'
#!/bin/bash
. $AGENT_ROOT/scripts/probes/_lib.sh
START=$(now_ms)
# ... do the check, set OK or HINT ...
probe_emit_ok "auth" "<evidence>" "$(($(now_ms) - START))"
# OR: probe_emit_fail "auth" "<hint>" "$(($(now_ms) - START))"
EOF
chmod +x $AGENT_ROOT/scripts/probes/<name>.sh

# Test it
$AGENT_ROOT/scripts/probes/<name>.sh

# Wire it into the row's probe block in resources/<cat>.json:
#   "probe": {"command": "$AGENT_ROOT/scripts/probes/<name>.sh", "timeout_sec": 10}

arg probe <id>      # confirm registry picks it up
```

## Refresh a credential (e.g. LinkedIn cookie)

1. Edit `$ENV_FILE` (use Python or single-quoted heredoc — never source/eval).
2. Manually re-probe ONCE: `$AGENT_ROOT/scripts/probes/li_agent.sh` (direct call, bypasses `min_interval`).
3. If ok, persist confirmed state into probe_status.json + the row's last_probe via Python (avoids re-probing and tripping rate-limit flags).
4. **Don't probe again for `min_interval_seconds`** — let cron pick it up naturally.

Example of step 3:
```python
import json, pathlib
from datetime import datetime, timezone
NOW = datetime.now(timezone.utc).astimezone().isoformat(timespec="seconds")
GOOD = {"ok": True, "layer": "auth", "evidence": "...", "latency_ms": 0, "checked_at": NOW}
ps = pathlib.Path("$ARG_HOME/observability/probe_status.json")
d = json.load(open(ps)); d["acc.agent.linkedin"] = GOOD
json.dump(d, open(ps, "w"), indent=2)
```

## Add a boundary

```bash
# Edit $ARG_HOME/policies/boundaries.json directly (it's small)
# After editing:
arg validate                                # confirm jsonschema + invariants pass
arg resolve <some-affected-cap-id>          # confirm verdict matches intent
```

Match clauses are AND within a rule. Be specific:
- `capability_id_regex` over `side_effects_any` when possible.
- `cost_class: paid` ≠ `cost_class: metered`. The first is for paid LLM endpoints; the second for stripe/ads/etc.

## Process the inbox

```bash
arg inbox list
arg inbox accept prop-XXX                   # promote to canonical
arg inbox reject prop-XXX --reason "..."    # drop with audit reason
```

Both emit events. Mined proposals default `approval_required: True`; even after accept, the cap must still resolve `yes-after-approval` (= ask Owner before invoking).

## Inspect what the policy hook caught today

```bash
arg events grep policy_block
```

Each entry has `rule_id`, `decision`, `tool_name`, `ts`. If you see a rule firing on a tool you intended to allow, the rule is too broad — tighten the match clause.

## Run the bypass corpus

```bash
$AGENT_ROOT/venv/bin/python3 $AGENT_ROOT/scripts/test_arg_policy_hook.py
```

Expect `12/12 passed`. If a case fails, the hook regressed — see `05_policy_hook.md` for what each case proves.

## Render fresh markdown views

```bash
arg render-views
ls $ARG_HOME/views/
```

Run after any registry edit. The `views/` directory is generated; never edit by hand.

## Validate after a batch edit

```bash
arg validate
```

Three layers run: jsonschema → ad-hoc shape → invariants. Exit 0 = clean. Exit 1 = N problems printed.

## Sanitize for OSS template

```bash
$AGENT_ROOT/scripts/arg_sanitize.py --idempotence-test
ls /tmp/arg-template-out/arg-template/
```

Output should include `idempotence: ok`. Never ship if FAILED.

## Recover from a corrupted JSON file

```bash
# Show what changed in the last commit (if $ARG_HOME is a git repo)
cd $ARG_HOME && git diff HEAD~1 -- resources/

# Or restore from backup
cp $AGENT_ROOT/backups/daily/<latest>.tar.gz /tmp/
tar xzf /tmp/<latest>.tar.gz -C /tmp/restore/
diff /tmp/restore$ARG_HOME/resources/<bad-file>.json $ARG_HOME/resources/<bad-file>.json
```

## Pause autofix for a row

Add the row to `ALWAYS_ASK_PATTERNS` in `$AGENT_ROOT/scripts/arg_autofix.py`:

```python
ALWAYS_ASK_PATTERNS = [
    ("acc.agent.linkedin", "auth"),
    # ... your row + layer ...
]
```

Effect: autofix escalates instead of attempting any SAFE_FIX. Reverse by removing the line.
