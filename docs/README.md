# Docs

Every planning and build doc lives in this folder.
`ARCHITECTURE.md` says why and what; the other files turn it into tasks that one agent can pick up and finish without asking questions.

## Files

| File | Who uses it | What it holds |
| --- | --- | --- |
| `ARCHITECTURE.md` | everyone | Decision, stack, data model overview, screens, layout, waves and streams |
| `README.md` | everyone | This index, how the waves run, shared conventions, the subagent prompt template |
| `contract.md` | everyone | Every API shape, enum, time rule and state machine. The single source of truth |
| `wave-0.md` | lead | Skeleton, shared files, stubs |
| `stream-template.md` | lead | Copy once per stream, as `<ID>-<name>.md` |
| `<ID>-<name>.md` | stream `<ID>` | <What the stream builds> |
| `wave-2.md` | lead and tester | Merge, end-to-end scenario, browser checks, rehearsal |
| `runbook.md` | anyone running the app | Start, use, recover |
| `deploy.md` | lead | Hosted copy |
| `decisions/` | everyone | Decision records |

## How the waves run

```
wave 0 (lead)
   |  commit on main
   v
wave 1, at most <N> streams at a time (one worktree and branch each):
   batch 1: <B1>  <B2>  <B3>   -> merge in order
   batch 2: <F1>  <F2>  <F3>   -> merge in order
   v
wave 2 (lead + tester)
```

- Wave 1 starts only after wave 0's exit check passes and is committed.
- No more than <N> streams run at the same time. Batches follow the merge order, so each batch merges before the next one starts.
- Each stream runs in its own git worktree on branch `stream/<id>`, created from `main` when its batch starts:
  `git worktree add ../<repo>-<id> -b stream/<id>`.
- Backend streams can finish in any order. Frontend streams build against wave 0 stubs and need no code change when real data arrives, because the shapes in `contract.md` are fixed.
- If a stream needs a contract change, it stops and reports it. The lead decides, updates `contract.md` and the shared files on `main`, and the streams rebase.

## Conventions every stream follows

**Ownership**
- Edit only the files your task file lists under "You own".
- Shared files (lead only): <list, for example the app entry point, database setup, models, enums, errors, every schema file, test fixtures, the API client, shared UI components, shared translations>.
- Need a shared change? Stop and report: file, change, reason.

**Backend**
- <Language, framework, database, package manager.>
- Business logic in plain service functions; HTTP handlers stay thin.
- Services raise typed errors (bad input, not found, rule broken); one place turns them into HTTP responses.
- Never write to a table another module owns (see `contract.md` "Table ownership"). Reading is allowed.
- Every function that writes uses one transaction.
- Tests: <framework>, with a fresh database per test.
- Lint: `<command>`.

**Frontend**
- <Framework, language, styling, data fetching, i18n.>
- Data only through the shared API hooks from wave 0. A missing hook goes in your page folder and is listed in your report.
- Every visible string goes through translation, in every supported language.
- Every screen handles loading, empty and error states.
- Lint: `<command>`.

**Definition of done for a stream**
1. Every checkbox in its task file is ticked.
2. Its tests pass and lint is clean.
3. Checked against the running app: endpoints with `curl`, screens in a real browser, every language.
4. Committed on its branch.
5. Report sent (template below).

## Subagent prompt template

Paste this as the prompt for each wave 1 subagent, with `<ID>` and `<FILE>` filled in.

```
You are stream <ID> in the <project-name> build.
Repo: <path>. Work only in your worktree on branch stream/<id>.

Read, in this order:
1. AGENTS.md
2. docs/ARCHITECTURE.md
3. docs/README.md (conventions, ownership)
4. docs/contract.md (API shapes; do not change them)
5. docs/<FILE> (your task)

Do every task in <FILE>, in order, ticking its checklist.
Edit only the files listed under "You own". If you need a change anywhere else, or to the contract, stop and report it instead.
Do not add dependencies beyond those in docs/ARCHITECTURE.md "Stack".
When done, commit on your branch and reply with:
- Built: <list>
- Cut or simplified: <list, with reason>
- Contract or shared-file requests: <list or none>
- How to verify: <commands or clicks>
- Branch: stream/<id>
```
