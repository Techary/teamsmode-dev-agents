# Delivery subagents

Four Claude Code subagents that take a product brief through to reviewed code: a product manager, a planner (technical lead), a developer and a reviewer. Copy the four `.md` files into your project's `.claude/agents/` directory (or `~/.claude/agents/` to use them everywhere). This README can sit alongside them; files without a `name` field are ignored as agent definitions.

If `.claude/agents/` did not exist when your session started, restart Claude Code once so it picks the directory up.

## Roles

| Agent | Owns | Decides | Tools |
| :- | :- | :- | :- |
| `product-manager` | Product spec | What and why: scope, priority, acceptance criteria | Read, Write, Edit, Glob, Grep |
| `planner` | Plan, task specs, ADRs | How: architecture, task breakdown, sequencing | Read, Write, Edit, Glob, Grep, Bash, Agent |
| `developer` | Code and tests for one task | Implementation detail within the task | Read, Write, Edit, Glob, Grep, Bash |
| `reviewer` | Review of one task | Verdict on the change | Read, Glob, Grep, Bash |

ADR means architecture decision record: one short file per decision that constrains how code is written.

The planner is the only agent with the `Agent` tool, so it is the only one that can spawn others. It dispatches the developer and reviewer per task and spawns the product manager to answer escalations. The developer and reviewer cannot spawn anything, which keeps the reviewer read-only and keeps the developer from reviewing its own work. Nesting stays within Claude Code's default depth limit of three layers.

## Flow

1. Write a brief and save it somewhere in the repository, for example `docs/brief.md`.
2. Ask for the spec: `Use the product-manager subagent to write the product spec from docs/brief.md`. Read `docs/delivery/product-spec.md`, answer its open questions and confirm its assumptions, then edit the spec or ask the product manager to.
3. Ask for delivery: `Use the planner subagent to plan and deliver docs/delivery/product-spec.md`. The planner reads the codebase, writes the plan, ADRs and task specs, then dispatches each task to the developer and reviewer in dependency order.
4. Read the planner's final report. Anything under "Needs human" is yours to decide. Answer it, then resume: `Use the planner subagent to continue delivery`.
5. Commit when you are happy. No agent commits.

You can also run step 3 without step 2; the planner spawns the product manager to write the spec if none exists. You lose the chance to check the spec before planning starts, so prefer the two-step version for anything non-trivial.

## Artefacts

Agents share state through files, not memory. Every run starts with a fresh context and reads what it needs from here.

```text
docs/delivery/
  product-spec.md           product manager
  plan.md                   planner
  decisions/ADR-<n>-<slug>.md   planner
  tasks/T-<n>.md            planner
  reports/T-<n>.md          developer
  reviews/T-<n>.md          reviewer
```

To change the location, edit the paths in all four agent files; they are stated in each one's Definitions section.

## Protocol

Three structured messages move between agents. Each agent file carries the format it sends and receives.

- **Push-back** (`P-<n>`), from developer or reviewer to planner: problem, what it blocks, evidence, two or three options with a recommendation. Evidence means a file and line, a quoted requirement, an ADR id or a test result.
- **Escalation** (`E-<n>`), from planner to product manager: same shape, plus a round counter.
- **Decision** (`E-<n>`), from product manager back: resolve, reject or needs human, with the spec changes made.

Round limits stop the agents arguing in circles:

- Developer and planner: two rounds on one problem, then the planner escalates.
- Planner and product manager: two rounds on one escalation, then it goes to you.
- Reviewer and developer: two review cycles per task, then the planner blocks the task and reassesses the task spec.

Every plan change must cite the push-back or escalation that caused it, and every spec change gets a change log entry.

## Tuning

- **Model**: add `model: sonnet`, `opus`, `haiku` or `fable` to any frontmatter. Left out, each agent follows Claude Code's subagent model order, which usually means your session's model. A cheaper model on the reviewer is a reasonable first saving; a cheaper model on the planner is not.
- **Memory**: add `memory: project` to the planner or reviewer to let it keep notes across sessions under `.claude/agent-memory/<name>/`. Note that this grants Write and Edit, which makes the reviewer no longer read-only.
- **Isolation**: add `isolation: worktree` to the developer to have each task run in its own git worktree.
- **Turn cap**: add `maxTurns: <n>` to the developer if runs are overrunning; the planner can resume a capped run.
- **Skills**: add a `skills:` list to preload project conventions (for example a style or API-conventions skill) into the developer and reviewer.
- **Permissions**: subagents inherit your session's permission mode unless you set `permissionMode` in their frontmatter.

Reference: https://code.claude.com/docs/en/sub-agents
