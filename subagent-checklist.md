## Subagent Spawn Checklist

Before spawning a subagent, verify ALL items below. If any fail, do direct execution instead.

- [ ] Task duration estimate > 2 minutes
- [ ] Task requires isolated environment (browser auth, OAuth, captchas, TTY)
- [ ] Task is truly independent of main session context
- [ ] No simpler tool call can accomplish the same result
- [ ] Preflight checks run and passed
- [ ] Task description includes numbered steps + exit criteria + max runtime
- [ ] Timeout set explicitly on the spawn call

## Anti-Patterns (Avoid)

- Spawning for single file edits (<30s tasks)
- Spawning when a direct call works
- Spawning without a timeout (defaults to infinity — bad)
- Spawning for research that a single fetch can do in 5s
- Parallel subs for dependent tasks (race conditions)

## When to Spawn

✅ Browser automation with auth flows
✅ Long-running downloads/builds (>3 min)
✅ Isolated testing of destructive operations
✅ Parallel independent workstreams (e.g., 4 separate PRs)

## When NOT to Spawn

❌ Single file write/edit (<30s)
❌ API call that returns JSON (<10s)
❌ Git operations (<20s)
❌ Simple shell commands (<10s)
❌ File reads or greps (<5s)
