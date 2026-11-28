# Architecture

Status: **<draft / decided by <owner> on <date>>**.
The details are a working plan and may change during the build.
Claims carry **[Hypothesis]** unless a source is cited.

## Goal

<What the system must let users do, for whom, and the constraints that matter (offline, hosted, data rules, deadline).>
<What is explicitly not a goal.>

## The choice

| Option | What it is | Difficulty | Scalability |
| --- | --- | --- | --- |
| A | <short description> | Low / Med / High | Low / Med / High |
| B | <short description> | Low / Med / High | Low / Med / High |
| C | <short description> | Low / Med / High | Low / Med / High |

**Decision: <option>** (<owner>, <date>).
Why: <reason>.
What is left out: <list>.

## Stack

| Layer | Choice |
| --- | --- |
| Backend | <language, framework, database> |
| Web | <framework, styling, data fetching, i18n> |
| API types | <how client types are generated from the server> |
| Tests | <unit, end-to-end> |
| Lint | <tools> |

Adding a dependency not listed here needs the owner's OK (AGENTS.md "Ask first").

## System overview

```
<diagram: users -> web -> API -> modules -> database>
```

| Module | Owns | Talks to |
| --- | --- | --- |
| `<module>` | <tables and rules> | <other modules, through which functions> |

## What is real and what is simplified

| Area | Real | Simplified or left out |
| --- | --- | --- |
| <area> | <what works for real> | <what is faked, and why> |

## Data model

<Overview only. Every column lives in `contract.md`.>

| Table | Owner module | Insert-only? | Purpose |
| --- | --- | --- | --- |
| `<table>` | `<module>` | yes / no | <purpose> |

## API contract

Every endpoint, shape and enum is in `contract.md`.

## Screens and roles

| Route | Screen | Roles |
| --- | --- | --- |
| `/<route>` | <screen> | <roles> |

## Repo layout

```
<repo>/
  AGENTS.md
  DESIGN.md
  docs/
  backend/
    app/
      main.py          shared
      <module>/        service, routes, schemas
    tests/
  web/
    src/
      api/             shared
      app/             shared
      components/      shared
      pages/<area>/    one folder per stream
  e2e/
  scripts/
```

## Build plan for parallel subagents

Three waves.
How they run, the ownership rules and the subagent prompt template are in `README.md`; every task is in its own file.

| Wave | Who | Time | Task file | Delivers |
| --- | --- | --- | --- | --- |
| 0 | lead | <estimate> | `wave-0.md` | Tooling, all tables, shared functions, every endpoint stubbed in its final shape, web shell with every route |
| 1 | <ID> <name> | <estimate> | `<ID>-<name>.md` | <deliverable> |
| 2 | lead + tester | <estimate> | `wave-2.md` | Merge, end-to-end test, browser pass, rehearsal, runbook |

Streams never edit the same file, and they call each other only through functions whose signatures wave 0 fixes.
Merge order: <order>.
Total: <estimate> **[Hypothesis]**.

## Main scenario

The end-to-end story the finished system must run, step by step.
Wave 2 turns it into the end-to-end test.

1. <step>
2. <step>
3. <step>

## Open items

1. <open item>
