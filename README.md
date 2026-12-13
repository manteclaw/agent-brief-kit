# agent-brief-kit

**The brief is the product.** Most subagent failures aren't model failures —
they're brief failures: no exit criteria, no timeout, no failure handling, and a
result that comes back as "it didn't work" with no logs.

This kit is the paperwork layer that fixes that: a fill-in task template and a
pre-spawn checklist, distilled from a production setup that runs on delegated
briefs every day.

## What's in here

| File | What it is |
|---|---|
| `subagent-task-template.md` | The brief template: required header (task, priority, max runtime, exit criteria), numbered verifiable steps, expected deliverables, forbidden outputs, failure handling, a verification step, plus guidance on parallel execution, decision heuristics, trust verification, and atomic config updates. Ends with a fully worked example brief (placeholders only). |
| `subagent-checklist.md` | The spawn gate: seven checks to pass before spawning, the anti-pattern list, and when to / when not to spawn at all. |

## The pattern: spawn → yield → collect

1. **Spawn** — write the brief from the template, pass the checklist, then spawn
   with your runtime's spawn call. Set the timeout explicitly; never rely on a
   default.
2. **Yield** — end your turn. Don't busy-poll for status; polling burns the
   turns you spawned the subagent to save.
3. **Collect** — completion results arrive as new messages. Process them as
   they land, verify each deliverable against the brief's verification step,
   and aggregate when all are done.

## The rules that matter most

- **Duration floor.** If the task takes under ~2 minutes, do it directly.
  Spawning has overhead; a 30-second file edit never survives it.
- **Independence check.** Parallel subagents only for tasks with no shared
  state and no ordering dependencies. Dependent tasks in parallel = race
  conditions.
- **No simpler tool call.** If one direct call does the job, the subagent is
  waste.
- **Timeout, always.** A spawn without an explicit timeout can hang forever.
- **Verifiable steps.** Every step is "run X", "create file Y", "check Z
  exists" — never "look into it".
- **Failure handling is part of the brief.** What to do when a step fails, when
  auth blocks, when the result is unexpected — decided before the spawn, not
  improvised after.
- **Verify at the source of truth.** A wrapper's error message is a claim, not
  a fact. Check the actual state before reporting failure.

## Anti-patterns

- Spawning for a 30-second file edit
- Spawning without a timeout
- Parallel subs for dependent tasks
- Spawning 12 subs for 12 similar tasks (rate-limit death)
- Polling for status instead of yielding
- Accepting "it didn't work" without logs

## Usage

Copy the template, fill in every field, run the checklist, spawn. The worked
example at the end of `subagent-task-template.md` shows a complete brief with
placeholder values — swap in your own platform, CLI, and paths.

Runtime-neutral: wherever the template says "your runtime's spawn call", use
whatever your agent framework calls it.

## License

MIT
