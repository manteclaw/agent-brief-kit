## Subagent Task Template

Every subagent task MUST include these fields. No exceptions.

### Required Header
```
Task: <one-line description>
Priority: <critical | high | medium | low>
Max Runtime: <minutes> (default: 30)
Exit Criteria: <what "done" looks like>
```

### Required Sections

**1. Numbered Steps**
- Step 1: <specific action>
- Step 2: <specific action>
- ...
Each step must be verifiable ("run X", "create file Y", "check Z exists")

**2. Expected Deliverables**
- File paths: `<project-dir>/<filename>`
- URLs: `https://...`
- Confirmation text: "<exact string the result should contain>"

**3. Forbidden Outputs**
- Do NOT dump raw source without analysis
- Do NOT return "it didn't work" without logs
- Do NOT guess — check facts
- Do NOT create files outside the agreed working directories

**4. Failure Handling**
- If step N fails: <what to do>
- If blocked by auth: <report and stop>
- If result is unexpected: <diagnose before retry>

**5. Verification**
- After completion, run: <specific check command>
- Confirm deliverable exists: `ls -la <path>`

### 6. Parallel Execution Guide

**When to spawn subagents in parallel:**
- Tasks are independent (no shared state or ordering dependencies)
- Expected runtime >30 seconds per task
- Workstreams are distinct (e.g., research Provider A vs. research Provider B)
- Rate limits won't be blown (see below)

**Maximum recommended parallel subs: 4–6**
- More than 6 risks hitting provider rate limits (many APIs cap around 30 requests/minute)
- Each subagent may spawn its own API calls; count total outbound requests
- If tasks are API-heavy, cap at 3 parallel

**Pattern: spawn → yield → collect**
1. Spawn all subagents with your runtime's spawn call (one call per sub, or batch if supported)
2. Immediately yield — end your turn and let the runtime run them
3. Wait for completion events to arrive as new messages
4. Do NOT busy-poll your runtime's subagent/session list calls
5. Process results as they come in; aggregate when all are done

**Example:**
```
Spawn 3 research tasks simultaneously:
- Sub A: Research Provider A pricing via <provider-a pricing URL>
- Sub B: Research Provider B pricing via <provider-b pricing URL>
- Sub C: Research Provider C pricing via <provider-c pricing URL>

Each sub returns: {provider, price_per_1m_tokens, free_tier_status}
Main session collects all three, builds comparison table.
```

**Anti-pattern:**
- Spawning 12 subagents for 12 similar tasks → rate limit death
- Spawning a subagent for a 5-second task → overhead > benefit
- Polling for status instead of yielding → wasted turns

### 7. Decision Heuristic

**Default to highest-ROI action when the requester is vague**
- "Do whatever you think is best" → pick the action that unblocks the most downstream work or has the longest-lasting payoff
- Example: if both "fix the recurring job" and "do the one-off task" are possible, fix the recurring job first (it pays off continuously)

**Ask once, then act — never repeat questions**
- If a required parameter is missing, ask once clearly
- If there's no answer, make a reasonable assumption and proceed
- Document the assumption in your blockers log
- Never send "just checking again" or "following up" messages

**Pre-flight: verify blockers before asking for help**
- Before asking the requester to fund an account or rotate a credential:
  1. Check if the resource is actually depleted (call the balance endpoint, test the key with a dry run)
  2. Check if there's an existing blocker entry for this issue
  3. Check if a workaround exists (fallback provider, cached response, etc.)
- Only escalate if all automated paths are exhausted

### 8. Trust Verification

**Never trust a wrapper's error message over the source of truth**
- SDK says "insufficient funds" → verify with the chain/explorer/API directly
- SDK says "request failed" → check the actual response or status endpoint for the real reason
- SDK returns 404 → verify the endpoint exists with a direct request before assuming it's dead

**Always verify state at the source before reporting failure**
- Pattern:
  1. Submit the operation via the SDK/client
  2. Capture the operation ID / transaction hash
  3. Poll the source of truth for the final status
  4. Check the status field (success vs. failure)
  5. If it failed, read the actual error/reason from the source
  6. Only THEN log the failure to your blockers log

**Example:**
```python
op_id = client.submit(payload)
result = source_of_truth.wait_for_result(op_id)
if result.status == "failed":
    # Don't trust the client's "submission failed" — check the source
    reason = source_of_truth.get_error(op_id)
    log_failure("submit", op_id, reason)
else:
    log_success("submit", op_id)
```

### 9. Atomic Config Updates

**Write new config to temp file, verify, then atomic rename**
- Never write directly to `.env`, `config.json`, or `settings.yaml`
- Pattern:
  1. Write to `.env.tmp` or `config.json.tmp`
  2. Validate: `python3 -c "import json; json.load(open('config.json.tmp'))"` or `source .env.tmp && echo $VAR`
  3. `mv config.json.tmp config.json` (atomic on POSIX)
  4. Verify: `cat config.json` shows expected content

**Never leave a config file in a partially-written state**
- If a write is interrupted (crash, kill -9, disk full), the file must remain valid
- Use `set -o noclobber` or atomic `mv` to prevent half-written files
- For shell: `echo "KEY=val" > .env.tmp && mv .env.tmp .env`
- For Python: write to `f"{path}.tmp"`, then `os.replace(f"{path}.tmp", path)`

**Always run a health check immediately after a config change**
- After updating `.env` or `config.json`:
  1. Run your service's health check (e.g. `python3 <health-check-script>`)
  2. Confirm the changed service reports healthy
  3. If unhealthy, roll back to the previous config (keep a `.bak` copy before the atomic swap)
  4. Log the change to your config-changes log

### Worked Example (placeholders — replace with your own specifics)
```
Task: Register an agent account on <Platform>
Priority: high
Max Runtime: 10
Exit Criteria: Agent registered with ID, account funded above the minimum, worker process running

Steps:
1. Check account balance via `<cli> --json balance <account>`
2. If below the platform minimum, report blocker and STOP
3. Register agent: `<cli> register --name="<AgentName>" ...`
4. Verify: `<cli> --json me` returns the agent object
5. Start the worker: `python3 <worker-script> --daemon`
6. Verify: `pgrep -f <worker-script>` returns a PID

Deliverables:
- Agent ID recorded in the blockers log (status: resolved)
- Worker PID recorded in the process registry

Forbidden:
- Do NOT create a new account/wallet without approval
- Do NOT commit credentials or private keys

Verification:
- `<cli> --json me` must return `{ok: true}`
```
