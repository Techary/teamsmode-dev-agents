# Delivery team

Four Claude Code agents that take a product brief through to reviewed code as an [agent team](https://code.claude.com/docs/en/agent-teams): a planner (technical lead), a product manager, a developer and a reviewer. The planner is the team lead: it is the session you start and talk to. It spawns the other three as teammates, each in its own tmux pane.

Agent teams are experimental in Claude Code. These definitions were tested with Claude Code 2.1.332 and tmux 3.4 on Linux.

## Set-up

1. Install [tmux](https://github.com/tmux/tmux/wiki/Installing).
2. Copy the four `.md` files from `agents/` into your project's `.claude/agents/` directory (or `~/.claude/agents/` to use them everywhere). This README can sit alongside them; files without a `name` field are ignored as agent definitions.
3. Start tmux in the project directory, then start the planner:

```bash
tmux new -s delivery
claude --agent planner --teammate-mode auto \
  --settings '{"env":{"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS":"1"}}'
```

The first time, Claude Code asks whether you trust the folder. The agent definitions load only from a trusted folder.

The flags turn agent teams on for this session only. Turning them on in a settings file also works, but it then applies to every session in the project, where any subagent Claude names launches as a teammate.

## Roles

| Agent | Runs as | Owns | Decides | Tools |
| :- | :- | :- | :- | :- |
| `planner` | Team lead, the main session | Plan, task specs, ADRs | How: architecture, task breakdown, sequencing | Read, Write, Edit, Glob, Grep, Bash, Agent, SendMessage |
| `product-manager` | Teammate | Product spec | What and why: scope, priority, acceptance criteria | Read, Write, Edit, Glob, Grep, SendMessage |
| `developer` | Teammate, one per task | Code and tests for one task | Implementation detail within the task | Read, Write, Edit, Glob, Grep, Bash, SendMessage |
| `reviewer` | Teammate, one per task | Review of one task | Verdict on the change | Read, Glob, Grep, Bash, SendMessage |

ADR means architecture decision record: one short file per decision that constrains how code is written.

Only the team lead can spawn or shut down teammates, so the planner is the only agent that can. Its `Agent` tool is limited to the three teammate types. The developer and reviewer cannot spawn anything, and the reviewer has no Write or Edit tool.

## Flow

1. Write a brief and save it somewhere in the repository, for example `docs/brief.md`.
2. Start the planner as shown above and ask for the plan: `Write the spec from docs/brief.md, then plan only`. The planner spawns the product manager, which writes `docs/delivery/product-spec.md` and lists its open questions.
3. Click into the product manager's pane and answer its questions, or edit the spec yourself. When the spec is ready the planner reads the codebase and writes the plan, ADRs and task specs, then stops.
4. Read the plan. Then ask for delivery: `Deliver the plan`, or bound it, for example `Deliver tasks T-1 to T-4`. The planner spawns a developer and then a reviewer for each task, up to three tasks at a time.
5. Read the planner's final report. Anything under "Needs human" is yours to decide. Answer it, then say `continue`.
6. Commit when you are happy. No agent commits.

You can type into any pane at any time to redirect that agent. Exiting the planner's session stops every teammate. Nothing is lost: start the planner again and say `continue`, and it carries on from the statuses in the plan with new teammates.

For a long delivery, exit and restart the planner between stages. Its context otherwise grows for the whole session.

## Who runs when

| Teammate | Starts | Shut down |
| :- | :- | :- |
| Product manager (`pm`) | When planning starts | When the plan and task specs are written |
| Product manager (`pm-E<n>`) | When an escalation comes up during delivery | When its decision is applied |
| Developer (`dev-T<n>`) | When its task is dispatched | When the task is approved or blocked |
| Reviewer (`rev-T<n>`) | When the developer reports the task done | When the task is approved or blocked |

Each developer and reviewer starts with a fresh context and reads only its own task. A developer stays up through its review so it can fix findings with its context intact.

## Artefacts

Agents share state through files, not memory. A team does not survive its session, so these files are what a new session continues from.

```text
docs/delivery/
  product-spec.md           product manager
  plan.md                   planner
  decisions/ADR-<n>-<slug>.md   planner
  tasks/T-<n>.md            planner
  reports/T-<n>.md          developer
  reviews/T-<n>.md          reviewer
```

These are the only files the agents write outside the code itself. Each agent is told to write nothing else, to keep scratch work out of the repository, and to read only the files its task points to. The reviewer treats any stray new file as a blocker. Reports and reviews of finished tasks are kept as a record for you; no agent reads them again.

To change the location, edit the paths in all four agent files; they are stated in each one's Definitions section.

## Protocol

Three structured messages move between agents. Each agent file carries the format it sends and receives.

- **Push-back** (`P-<n>`), from developer or reviewer to planner: problem, what it blocks, evidence, two or three options with a recommendation. Evidence means a file and line, a quoted requirement, an ADR id or a test result.
- **Escalation** (`E-<n>`), from planner to product manager: same shape, plus a round counter.
- **Decision** (`E-<n>`), from product manager back: resolve, reject or needs human, with the spec changes made.

How messages travel:

- Each teammate ends its turn with a path and a status line. That final message reaches the planner automatically.
- The reviewer sends "changes required" findings straight to the task's developer, and the developer tells the reviewer when the fixes are in. The planner sees each verdict but does not relay.
- Everything else goes through the planner.

Round limits stop the agents arguing in circles:

- Developer and planner: two rounds on one problem, then the planner escalates.
- Planner and product manager: two rounds on one escalation, then it goes to you.
- Reviewer and developer: two review cycles per task, then the planner blocks the task and reassesses the task spec.

Every plan change must cite the push-back or escalation that caused it, and every spec change gets a change log entry.

Decision records stay few. An ADR covers one architectural subject and is edited in place when the decision is refined; the plan's change log keeps the history. Changes to what the product does or shows are not ADRs: the planner passes them to the product manager, who edits the requirement in the spec.

Parallel tasks never edit the same file. Code that belongs in one file is built by one task or by tasks run in sequence. A supporting file several tasks need goes to one of them or to the group's final integration task.

New code files are the exception. The planner extends existing modules by default and gives a reason for each new file in a task's scope; the developer creates only those files and tests.

Code quality problems such as duplication, unused code or a needless file are minors and never cost a review cycle. The developer checks for them before reporting, fixes any the reviewer lists if a blocker sends the task back, and the planner puts the rest into the group's final integration task.

## Tuning

- **Model**: each definition sets `model`. The planner, product manager and reviewer run on Opus because they make decisions; the developer runs on Sonnet because its task is narrow and fully specified. A teammate's model is fixed when it is spawned.
- **Permissions**: every teammate starts in the planner session's permission mode, and teammate permission prompts appear in the planner's pane. To cut prompts, pre-approve your test and lint commands under `permissions.allow` in a settings file before you start. `--allowedTools` is not passed on to teammates in tmux panes.
- **Concurrency**: the planner keeps at most three tasks in flight. Change the number in `planner.md` if you want more panes and can afford the tokens; usage grows with every teammate that is working.

Things that work for subagents but not for teammates, so do not add them:

- `maxTurns` is ignored. There is no turn cap; watch the panes and press Escape in one to interrupt it.
- `isolation: worktree` does not isolate a teammate; it runs in the main working directory.
- `permissionMode` cannot be set per teammate.
- `skills` in a definition is not applied. Teammates load skills from project and user settings.
- `SendMessage` must stay in every `tools` list. Without it the planner cannot message or shut down teammates, and a teammate cannot approve its own shutdown.

Reference: https://code.claude.com/docs/en/agent-teams and https://code.claude.com/docs/en/costs#agent-team-token-costs
