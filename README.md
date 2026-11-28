# Codebase docs template

A docs-first template for codebases that are built by a lead plus parallel AI coding agents.
It holds no product code, only the docs that let several agents build one codebase at the same time without stepping on each other.

## Why docs first

Parallel agents fail in predictable ways: they edit the same files, invent different API shapes, and guess at decisions nobody made.
This template removes the guessing before any code exists.

- One **contract** fixes every table, enum, API shape and shared function signature up front.
- One **architecture** file says what is being built, why, and what is left out.
- Each agent gets one **task file** with the files it owns, the functions it may call, a checklist and an acceptance check.
- A **wave** plan says who runs when, how many agents run at once, and in what order their work merges.
- **AGENTS.md** gives every agent the same rules, boundaries and definition of done.

## How to use it

1. Click "Use this template" on GitHub, or copy the files into a new repo.
2. Fill in `AGENTS.md`: what the project is, owner, stack, commands, boundaries.
3. Write `docs/ARCHITECTURE.md`: goal, options with a ranked table, the decision, stack, data model, screens, repo layout, build plan.
4. Write `docs/contract.md`: the single source of truth every agent builds against.
5. Split the build into waves and streams in `docs/README.md`, then copy `docs/stream-template.md` once per stream.
6. Run wave 0 yourself (or with one lead agent): skeleton, shared files, every endpoint stubbed in its final shape.
7. Start the wave 1 streams with the subagent prompt in `docs/README.md`, each in its own git worktree and branch.
8. Run wave 2: merge, end-to-end test, browser pass, rehearsal, and write `docs/runbook.md`.

Search for `<` to find every placeholder left to fill.

## Files

| File | What it holds |
| --- | --- |
| `AGENTS.md` | Agent instructions: project summary, rules, commands, boundaries, definition of done |
| `DESIGN.md` | UI design guide: direction, color, typography, layout, screen patterns, acceptance |
| `docs/README.md` | Docs index, how the waves run, ownership conventions, subagent prompt template |
| `docs/ARCHITECTURE.md` | Goal, options, decision, stack, system overview, data model, screens, repo layout, build plan |
| `docs/contract.md` | Time rules, identifiers, enums, tables, ownership, shared functions, API, state machines, roles |
| `docs/wave-0.md` | Lead task file: tooling, database, shared functions, stub routes, web shell |
| `docs/stream-template.md` | Task file for one parallel stream; copy once per stream |
| `docs/wave-2.md` | Integration task file: merge, tuning, end-to-end test, browser pass, rehearsal |
| `docs/runbook.md` | How to start, use and recover the running app |
| `docs/deploy.md` | Hosted copy: services, branches, variables, checks |
| `docs/decisions/` | One short record per decision, numbered |
| `LICENSE` | MIT license for the template itself; replace it in your project if needed |

## Conventions baked in

- Markdown keeps one sentence per line, so diffs stay readable.
- Claims carry a status label: **[Decision]**, **[Hypothesis]** or **[Verified]**.
- An agent suggestion is never recorded as a decision until the owner confirms it.
- Every design choice offers at least two options, ranked on difficulty and scalability in a table.
- Decided docs keep dated change notes and mark old values as superseded instead of deleting them.

## License

MIT, see [LICENSE](LICENSE).
