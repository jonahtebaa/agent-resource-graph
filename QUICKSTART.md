# ARG Quickstart

1. Copy this template into `$ARG_HOME/` (or your agent's identity layer).
2. Replace placeholders ($AGENT_HOME, $ENV_FILE, owner.example, etc.) with your real values.
3. Install the `arg` CLI from `bin/arg` in the upstream repo (this template ships only the registry data, not the runtime).
4. Validate: `arg validate`. Render views: `arg render-views`.
5. Wire probes for your atoms. Wire the policy hook into your harness PreToolUse.

## What's in this template

This template ships **registry data only** — the JSON files that define atoms, capabilities, boundaries, and routines. The runtime CLI (`bin/arg`), schemas, hook scripts, and probe scripts are NOT included; clone the upstream repo for those. The split is intentional: the template lets you fork the data model without inheriting our runtime opinions, but you'll need both to run.

## Known limitations

These are real limitations of the current ARG codebase that you should know about before adopting:

1. **Hook is not fully data-driven.** The PreToolUse hook enforces a hard-coded list of rule IDs. Adding a new `severity: hard` rule to `boundaries.json` does NOT automatically gain runtime enforcement — you must update the hook code as well. Generic rule matching is on the roadmap.
2. **Probe command allowlist is shell-prefix based.** `_probe_command_allowed()` accepts any command starting with a trusted prefix and runs it via `bash -c`. A malicious probe registered through the inbox path could append arbitrary shell. Mitigation: probes go through the inbox proposal flow + main-actor accept, never direct registry write.
3. **Sanitizer ships data, not a runnable distribution.** Item 13 of the round-table review: the output is the registry-only fork target, not a one-step runnable agent.
4. **jsonschema validation silently no-ops if the `jsonschema` package is missing.** Install it explicitly to ensure the schema layer runs.
5. **No multi-OS portability.** Hard-coded POSIX paths. Forks should redirect via `ARG_HOME` / `AGENT_ROOT` env vars.
6. **No schema-version enforcement.** Field `schema_version: "1.0"` exists but isn't compatibility-checked across upgrades.

See `ROUND_TABLE_REVIEW.md` (in `docs/`) for the full review trail and remediation order.
