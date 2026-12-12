# Claude-native team plugin: design

## Goal

An orchestrator session runs a small team. Specialists show up in the desktop sidebar, and the user can talk to any of them directly. A specialist runs parallel workers when it has independent tasks. The orchestrator proposes new specialists and the user approves them. The design has to stay cheap.

## Phase 0 results (2026-12-12)

The test used one Sonnet specialist session started by the orchestrator, with two Haiku workers that used the built-in `general-purpose` subagent with `isolation: "worktree"`. Worker A committed its file and worker B did not.

| Question | Result |
|---|---|
| Can a specialist run parallel workers in isolated worktrees with no custom agent file? | Yes. Each worker got its own worktree and branch under `.claude/worktrees/`. |
| Do finished workers wake the specialist? | Yes, once per worker. The specialist was woken 4 times in total. |
| Does the orchestrator hear about specialist turns it did not start? | Yes. It got a note at the end of every specialist turn, which came to 3 notes (`DISPATCHED`, `WAITING 1/2` and `WORKERS-DONE`). Notes arrive even while workers are still running. |
| Does a specialist's SendMessage wake the orchestrator? | Yes. The `DIRECT:` line sent after a user-driven turn started an orchestrator turn by itself. |
| Does a user-driven specialist turn reach the orchestrator without that message? | Yes, but late. The note arrived only with the orchestrator's next user message, so the `DIRECT:` line is what makes it immediate. |
| Do worker worktrees survive? | Both survived for at least 14 minutes, the uncommitted one included. An earlier run saw them deleted within minutes. Cleanup is unpredictable in both directions, so the design has to manage worktrees itself. |
| What does a session cost to carry? | The specialist's context was 79k tokens with only 14k of conversation. MCP connector tools were 21.5k, system tools 20k, system prompt 11.7k and the skills list 7.7k. |

The biggest cost driver is that **every specialist turn wakes the orchestrator**. Each wake rereads the orchestrator's whole context from cache. The design keeps the orchestrator small and its turns trivial, and Phase 2 measures what one wake costs.

## Pilot results (2026-12-12)

The pilot ran the plugin with two specialists.

| Question | Result |
|---|---|
| Where are worker worktrees cut from? | Main, not the specialist's branch. All three workers in the first batch started at main's tip and had to merge the specialist's branch before editing. |
| Which specialist turns wake the orchestrator? | Every one, including an idle reviewer's first `WAITING` and a specialist's `WAITING` after only dispatching workers. |
| How large were the contexts after the first tasks? | 100k for the plugin specialist (35k of it conversation), 74k for an idle reviewer, and 220k for the orchestrator (149k of it conversation from the earlier design discussion). |
| Can a specialist run parallel workers in the foreground? | No. The Agent tool accepted `run_in_background: false` for two workers in one message and still launched both in the background. |

## Design

### Tiers

| Tier | What it is | Where it works | Model |
|---|---|---|---|
| Orchestrator | The session where the user sets up the team | Main checkout, never edits project files | Stronger than Sonnet (user's choice), with a small context |
| Specialist | A linked session started with `start_session` | Its own app worktree, with one branch per task | Sonnet, from its role |
| Worker | The built-in `general-purpose` subagent with `isolation: "worktree"` | Its own worktree, cut from main, then reset to the specialist's task commit before editing | Haiku for mechanical work, Sonnet otherwise |

### Plugin contents

The plugin is one skill (`team`) and a marketplace entry. The skill holds the orchestrator's instructions and the brief template it sends to each new specialist. Specialists get their instructions from that brief, so they need no skill of their own, and every session's skills list grows by only one line.

### State

There is one file per team, `~/.claude/teams/<repo-name>.md`. Only the orchestrator writes it, so there are no conflicts, and only the orchestrator reads it. It lives outside the repo so it never gets committed. It has three parts.

```markdown
Repo: C:/code/app | base branch: main

## Roster
- frontend | local_... | UI, styling, client tests | not: API, schema, deploy | sonnet

## Open
### T3 Make inbox text readable [working]
- T3.1 frontend: Increase inbox text size [done at abc1234 | checks: npm test]
- T3.2 qa: Check readability [needs-user]
- Decided: base size 15px (user, Dec 12)
- PR: open #12
- PR plan: frontend publishes T3.1 abc1234, T3.2 def5678
- T3.3 frontend: Open PR with T3.1 abc1234 and T3.2 def5678 [working]

## Closed
- T2 Fix login redirect (Dec 10)
```

The orchestrator reads the file only when it routes new work, answers a status question, or has just been compacted or replaced. It never reads the file on a routine turn.

The Threads idea from PR #8 maps onto the Open and Closed sections. Topics without tasks, deferred topics and the orchestrator's own questions all live there. The planned-PR idea from PR #9 becomes a `PR:` decision line (`undecided`, `open`, `merged` or `none`), a `PR plan:` line naming the reviewed commit of each task, and a publish task for the publishing specialist. Because publishing is a task, the normal closing rule keeps a Thread open until its PR exists, or is merged when the user asked for that. The orchestrator confirms the PR through the app's per-session PR tracking before marking the publish task done and records its number, so the file stores no CI or merge state.

### Flows

**Team setup and new roles.** The orchestrator proposes the smallest roster that fits, with each role's scope, exclusions and model. If the team file already exists, it reads it first and keeps what it holds. After the user approves in chat, it writes the repo path, base branch and roster, and starts each specialist with `start_session` (`user_asked`, `use_worktree: true`, the role's model). When a request fits no existing role, the orchestrator proposes a new one and waits for the user, because the platform refuses to start sessions on turns that another session's report triggered.

**Assigning work.** The orchestrator adds the task under its Thread, sends it with `SendMessage`, and ends its turn. A task that builds on or reviews earlier work names the commits to start from, and other tasks start at the base branch.

**Specialist turns.** A new specialist with no task replies `WAITING` without reading the project. A specialist does small tasks itself and commits its work on the task branch. For independent pieces, it starts background workers and ends its turn. Every specialist turn ends with exactly one status line, which the orchestrator receives as a note without anything being sent.
- `REPORT T3.1 done | branch: <branch> at <commit> | checks: <what it ran>` (or `blocked` or `needs-user`) when a task changes state.
- `WAITING` when it has no task yet or is only waiting for workers. The orchestrator takes no action on these.

**Workers.** Each worker gets a commit to start from, a bounded assignment and file limits, and commits its result on its branch. The specialist merges the branch, reruns the checks itself, and then removes the worker's worktree and branch without forcing either.

**Direct user work.** When the user starts a turn in a specialist's chat and it creates, changes or finishes work, the specialist commits any change and ends by sending the orchestrator one `DIRECT:` line with the branch and commit. That message wakes the orchestrator right away.

**Questions.** A specialist asks the user in its own chat, where the sidebar marks it as needing input, and reports `needs-user`. The orchestrator asks Thread-level questions in its own chat and records the answers in the file.

**Closing and replacing.** The orchestrator closes a Thread once its tasks are done with checks listed (the publish task included, when the Thread expects a PR) and nothing is open, then moves the Thread to Closed as one line. A deferred Thread stays open, as does a Thread with no tasks until the user says it is settled. To replace a session whose context is full, it has the old one commit its work, then starts a new one with the same brief plus the Thread's state, and the new session can read the old transcript through the app if it needs more.

### Rules the skill keeps from the Codex version

1. The orchestrator coordinates and never does task work.
2. Roles stay narrow. When nothing fits, the orchestrator proposes a role and waits.
3. Dispatch and yield. Nobody waits on another agent or polls.
4. Cross-domain work goes through the orchestrator, and workers report only to their specialist.
5. Done means checked by the owner, with the checks named. A report is a claim until its checks are visible.
6. Never invent consent, and treat a recommendation as something other than an approval.
7. Threads are named for what the user wants, use only two levels, and close explicitly.

### Cost rules

- No routine reads of shared state.
- One status line per specialist turn, and no acknowledgements in either direction.
- Workers only for parallel or substantial work.
- A stronger model than Sonnet for the orchestrator (the user picks which), on condition that its context stays small. Cost is roughly turns × context size × model price.
- Sonnet by default for specialists and Haiku for mechanical workers. Opus for either only when the user picks it.
- Few specialists, because each one carries about 65k tokens of fixed context on every turn.

## Left out on purpose

These can come back when real use shows a need. They are a separate principles doc, a custom worker agent, per-specialist checkpoint files, a compaction hook, the side-pane mod, Codex workers (parked) and migration from the Codex SQLite register.

## Phase 2 checks

- The cost of one orchestrator wake on a non-final note. If it is high, an option is to detach specialists to top level and group them with a sidebar section, so only their explicit messages reach the orchestrator.
- Whether connectors can be turned off for a specialist session, which would save up to 21.5k tokens per turn.
