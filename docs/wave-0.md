# Wave 0: skeleton and contract

Owner: the lead (one agent or a person).
Time: <estimate>.
Status: <not started / in progress / done on date>.

Goal: every shared file exists and is final, every endpoint returns data in its final shape, every screen has a placeholder, so the wave 1 streams can work in parallel without touching each other.

## You own

Everything.
After this wave, the files listed as "shared" in `README.md` belong to the lead only.

## Tasks

### 1. Repo and tooling

- [ ] Backend project with the dependencies from `ARCHITECTURE.md` "Stack".
- [ ] Web project with the dependencies from `ARCHITECTURE.md` "Stack".
- [ ] Dev proxy from the web app to the API.
- [ ] One script that starts both apps and stops both on Ctrl+C.
- [ ] Scripts for test, lint, typecheck, build and API type generation.
- [ ] `.gitignore` for local databases, dependencies, build output and test results.
- [ ] README "Run" section: prerequisites, start command, URLs.

### 2. Database

- [ ] Database setup with foreign keys on and one session per request.
- [ ] Every table from `contract.md`, with enums in one shared file.
- [ ] Insert-only tables refuse `UPDATE` and `DELETE` at the database level (for example a trigger that aborts with `append-only: <table>`).
- [ ] Test fixture: a fresh database per test, plus a test client.
- [ ] Test: one row in each insert-only table, then update and delete must fail.

### 3. Shared functions

- [ ] Every function in `contract.md` "Shared functions" exists with its final signature.
- [ ] Real where cheap; otherwise a stub that returns a value of the right shape. Mark which stream makes each stub real.
- [ ] A tiny seed with just enough data for every screen to show something.

### 4. Schemas and stub routes

- [ ] A schema file per module with every model from `contract.md`.
- [ ] A routes file per module with every endpoint from `contract.md`. Stubs return a fixed example of the right shape.
- [ ] The app mounts every router under `/api` and seeds an empty database on startup.
- [ ] `curl` every endpoint once; each response matches `contract.md`.

### 5. Web shell

- [ ] Generated API types, committed.
- [ ] Typed fetch helpers that throw on non-2xx with the `detail` text.
- [ ] One data hook per endpoint.
- [ ] Router with every route from `ARCHITECTURE.md` "Screens and roles", each pointing to a placeholder page.
- [ ] Navigation filtered by role, role switch, language switch.
- [ ] Shared format helpers (time, duration) and shared state components (loading, empty, error).
- [ ] Translation setup with the shared strings filled in every language.

### 6. Commit

- [ ] Lint and typecheck clean, tests green.
- [ ] Commit on `main`: "Wave 0: skeleton, contract, stubs".
- [ ] Create the batch 1 worktrees: `git worktree add ../<repo>-<id> -b stream/<id>`.

## Exit check

- The start script runs both apps with no errors.
- Every route renders its placeholder, in every language, for every role.
- Every endpoint answers with the shape in `contract.md`.
- The insert-only test passes.

## Notes from the build

<Anything the streams should know that the contract does not say.>
