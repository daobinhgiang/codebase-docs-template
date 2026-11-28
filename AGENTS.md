# <project-name> - Agent Instructions

## What this project is

<One paragraph: what the product does, for whom, and what this repo holds.>

- **Status:** <spec phase / wave 0 / wave 1 batch N / wave 2>.
- **Owner:** <name>.
- **Repo / remote:** <owner/repo>, <private or public>.
- **Stack:** <stack>, decided <date>. See `docs/ARCHITECTURE.md`.

## How to advise

Applies whenever the owner is consulted about a new feature, architecture, tool, data model or any other design choice.

- Always offer more than one option (at least 2, usually 3).
- Rank every option on **technical difficulty** and **scalability**, in a table.
- State the recommendation, why, what is left out, and what the owner needs to decide.
- End with what the owner can or should do next.

| Option | What it is | Difficulty | Scalability |
|---|---|---|---|
| A | <short description> | Low / Med / High | Low / Med / High |
| B | <short description> | Low / Med / High | Low / Med / High |

## Read this first

1. This file.
2. `docs/ARCHITECTURE.md`.
3. `docs/contract.md`, before touching any table, API or shared function.
4. Your task file in `docs/`, if you are a stream.

## Doc map

| Path | What it holds | Who may change it |
|---|---|---|
| `docs/ARCHITECTURE.md` | Decision, stack, screens, repo layout, build plan | Agent after the owner's OK |
| `docs/README.md` | Docs index, waves, ownership rules, subagent prompt | Agent after the owner's OK |
| `docs/contract.md` | Every table, enum, API shape, shared function and state machine. Single source of truth | Lead only, after the owner's OK |
| `docs/wave-0.md`, `docs/<stream>.md`, `docs/wave-2.md` | One task file per wave and stream | Agent after the owner's OK |
| `docs/runbook.md` | Start commands, usage path, recovery steps | Agent after the owner's OK |
| `docs/deploy.md` | Hosted copy: services, branches, variables | Agent after the owner's OK |
| `docs/decisions/` | Decision records | Owner decides, agent writes it up |
| `DESIGN.md` | UI design guide | Agent after the owner's OK |

### Change-to-doc mapping

| When you change | Also update |
|---|---|
| A table, enum or API shape | `docs/contract.md` (lead only) |
| A command or the stack | This file and `docs/ARCHITECTURE.md` |
| The deploy setup | `docs/deploy.md` |
| A user-facing flow | `docs/runbook.md` |

## Commands

- Run the app: `<command>`.
- Backend checks: `<test and lint command>`.
- Web checks: `<test, lint, typecheck and build command>`.
- End-to-end: `<command>`.
- Deploy: `<command or branch>`.

## Architecture snapshot

<Three to five lines: modules, how they talk, where data lives, what is deliberately simplified.>

## Conventions

- Language: <languages the UI must support>.
- Commits: <rules, for example no agent co-author line>.
- Markdown: one sentence per line in long files.
- Claims carry **[Decision]**, **[Hypothesis]** or **[Verified]**.

## Testing and definition of done

- Bug fix: reproduce it end to end first, as close as possible to how a user hits it.
- UI work: check it in a real browser and be picky about pixel-level detail.
- Lint, test failures and flaky tests get fixed even when unrelated to the current task.
- Done means: tests pass, matching docs updated, verified in the running app.

## Boundaries

**Always**
- Label unverified claims as hypotheses.
- <Commit policy, for example commit every finished, checked change right away.>

**Ask first**
- Push.
- Adding a dependency, service or hosted component.
- Sending project data to an external service.
- Changing scope.

**Never**
- Commit secrets or real customer data.
- Edit generated files or CHANGELOG.md by hand.
- Record an agent suggestion as a decision.

## Data, security and confidentiality

<What data is sensitive, where it may live, and what needs the owner's OK before it leaves.>

## Decisions and open questions

- Decisions (full records in `docs/decisions/`):
  1. **<date>:** <decision> (<who>).
- Open questions:
  1. <question>.

## Keeping this file current

- Update it when the stack, commands, doc layout or rules change.
- Keep it an entry point, not an encyclopedia.
