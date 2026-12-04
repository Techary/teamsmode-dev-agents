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
| `reviewer` | Teammate, one per stage | Review of one stage | Verdict on each task in the stage | Read, Glob, Grep, Bash, SendMessage |

ADR means architecture decision record: one short file per decision that constrains how code is written.

Only the team lead can spawn or shut down teammates, so the planner is the only agent that can. Its `Agent` tool is limited to the three teammate types. The developer and reviewer cannot spawn anything, and the reviewer has no Write or Edit tool.

## Flow

1. Write a brief and save it somewhere in the repository, for example `docs/brief.md`.
2. Start the planner as shown above and ask for the plan: `Write the spec from docs/brief.md, then plan only`. The planner spawns the product manager, which writes `docs/delivery/product-spec.md` and lists its open questions.
3. Click into the product manager's pane and answer its questions, or edit the spec yourself. When the spec is ready the planner reads the codebase and writes the plan, ADRs and task specs, then stops.
4. Read the plan. Then ask for delivery: `Deliver the plan`, or bound it, for example `Deliver tasks T-1 to T-4`. The planner spawns a developer for each task, up to three at a time, and one reviewer when every task in a stage is done.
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
| Reviewer (`rev-S<n>`) | When every task in the stage is reported done | When every task in the stage is approved or blocked |

Each developer starts with a fresh context and reads only its own task; each reviewer reads only its stage's tasks. A developer stays up, idle, through its stage's review so it can fix findings with its context intact.

A plan has a few stages of three to five tasks each. A task is a coherent piece of a stage, such as a feature slice end to end or an adapter with its tests, because every task carries a spec, a report and a review.

## Artefacts

Agents share state through files, not memory. A team does not survive its session, so these files are what a new session continues from.

```text
docs/delivery/
  product-spec.md           product manager
  plan.md                   planner
  decisions/ADR-<n>-<slug>.md   planner
  tasks/T-<n>.md            planner, current stage only
  reports/T-<n>.md          developer, current stage only
  reviews/S-<n>.md          reviewer, current stage only
```

These are the only files the agents write outside the code itself. Each agent is told to write nothing else, to keep scratch work out of the repository, and to read only the files its task points to. The reviewer treats any stray new file as a blocker. When every task in a stage is done, the planner closes the stage: it writes a short outcome into the plan, deletes the stage's task specs, reports and review, and consolidates the ADRs. It deletes only files you have already committed, so nothing is lost: uncommitted ones stay until you commit, and the next close or restart removes them. On restart, the planner cleans up any done work left on disk from earlier runs first.

To change the location, edit the paths in all four agent files; they are stated in each one's Definitions section.

## Protocol

Four structured messages move between agents. Each agent file carries the format it sends and receives.

- **Push-back** (`P-<n>`), from developer or reviewer to planner: problem, what it blocks, evidence, two or three options with a recommendation. Evidence means a file and line, a quoted requirement, an ADR id or a test result.
- **Escalation** (`E-<n>`), from planner to product manager: same shape, plus a round counter.
- **Design concern** (`D-<n>`), in a developer report or the review: a design problem with evidence and a consequence for the product or platform, raised even when the code meets its spec. It never blocks the task; the planner checks it and fixes the plan, rules against it or escalates, and records the ruling before the stage closes.
- **Decision** (`E-<n>`), from product manager back: resolve, reject or needs human, with the spec changes made.

How messages travel:

- Each teammate ends its turn with a path and a status line. That final message reaches the planner automatically.
- The reviewer sends "changes required" findings straight to each affected developer, and the developer tells the reviewer when the fixes are in. The planner sees each verdict but does not relay.
- Everything else goes through the planner.

Round limits stop the agents arguing in circles:

- Developer and planner: two rounds on one problem, then the planner escalates.
- Planner and product manager: two rounds on one escalation, then it goes to you.
- Reviewer and developer: the same pair keeps going until the blockers are fixed. If a blocker is still open after two fix rounds, the reviewer marks the task stuck and the planner rules or fixes the task spec. A new developer is spawned only when the task itself was wrong.

Every plan change must cite the push-back or escalation that caused it, and every spec change gets a change log entry.

Decision records stay few. An ADR covers one architectural subject and is edited in place when the decision is refined or reversed; the plan's change log keeps the history. There are no superseded files, and an ADR that no longer constrains future work becomes a line in the plan and is deleted. Changes to what the product does or shows are not ADRs: the planner passes them to the product manager, who edits the requirement in the spec.

Parallel tasks never edit the same file. Code that belongs in one file is built by one task or by tasks run in sequence, and so are tasks that use the same external resource, such as a port, container or database. A supporting file several tasks need goes to one of them or to the stage's final integration task.

Tasks state outcomes, not operations. Each task spec gives the goal and the problem behind it, the current state of the code as the planner checked it before dispatch, and acceptance criteria as observable behaviour. Its Scope is a guide, not a fence: the developer may change any file the goal needs, such as a dependency file, fixture or shared helper, and explains each in the report. It pushes back only for a contradiction, an impossible criterion, or a file it may not touch. Where the task's description of the code is wrong or an instruction is ambiguous, the developer delivers the goal against the real code and says what differed.

The reviewer blocks a task for an unmet acceptance criterion, a failing check, a fault in access, data safety or concurrency, a fault left as a TODO or skipped test, or a breach of good practice: duplicated logic, needless complexity, mixed responsibilities, code split into a file per piece of logic, or a broken ADR. It judges the outcome, not the letter of the spec: a different implementation that meets the goal is not a fault. Formatting and lint style are minors; the developer runs the formatter and the linter's fixes before reporting. It checks structure across the whole stage, where duplication and file sprawl show. Naming, comments, docs and small simplifications are minors: listed once, never debated, never a reason to send a task back. The planner lists them in its final report.

Faults are never deferred. A fault anyone finds, including one that predates the stage, is fixed in the current stage unless it needs a product decision. The skeleton stage sets up a formatter, linter and type checker if the project has none, so style rules are checked by tools.

The plan's Architecture section lists every module and the responsibility it owns. Code is grouped by responsibility; a new file needs a new responsibility.

Each developer report records when the last full check (test suite, linter, type checker) ran and its result, and that check must run after the last code change.

## Tuning

- **Model**: each definition sets `model`. The planner, product manager and reviewer run on Opus because they make decisions; the developer runs on Sonnet because its task is narrow and fully specified. A teammate's model is fixed when it is spawned.
- **Permissions**: every teammate starts in the planner session's permission mode, and teammate permission prompts appear in the planner's pane. To cut prompts, pre-approve your test and lint commands under `permissions.allow` in a settings file before you start. `--allowedTools` is not passed on to teammates in tmux panes.
- **Concurrency**: the planner keeps at most three tasks in progress. Tasks waiting for review do not count. Change the number in `planner.md` if you want more panes and can afford the tokens; usage grows with every teammate that is working.

When you edit an agent file, give each rule its reason and keep absolute wording ("never", "only") for hard limits. The models follow instructions literally, and a bare absolute gets applied where it makes no sense; this is behind most of the slowness earlier versions of these files caused. Each file also asks its agent to avoid spending time that can be avoided, following Anthropic's guidance for agent teams.

Things that work for subagents but not for teammates, so do not add them:

- `maxTurns` is ignored. There is no turn cap; watch the panes and press Escape in one to interrupt it.
- `isolation: worktree` does not isolate a teammate; it runs in the main working directory.
- `permissionMode` cannot be set per teammate.
- `skills` in a definition is not applied. Teammates load skills from project and user settings.
- `SendMessage` must stay in every `tools` list. Without it the planner cannot message or shut down teammates, and a teammate cannot approve its own shutdown.

Reference: https://code.claude.com/docs/en/agent-teams and https://code.claude.com/docs/en/costs#agent-team-token-costs
