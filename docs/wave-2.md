# Wave 2: integration and rehearsal

Owner: the lead, plus one tester subagent for the browser pass.
Time: <estimate>.
Goal: the main scenario runs from a cold start, three times in a row, in every language, with nothing that looks off.

## Tasks

### 1. Merge

- [ ] Merge in order: <stream branches, in the merge order from `ARCHITECTURE.md`>.
- [ ] Regenerate API types; they should not change, because the contract is fixed.
- [ ] Run every test, lint and typecheck. Fix anything red before going on.
- [ ] Remove wave 0 stub data that is no longer used.
- [ ] Remove the git worktrees.

### 2. Tune the scenario

- [ ] Reset, then check that the main scenario's numbers look right.
- [ ] If a number is off, change the seed data, not the rules.

### 3. Promote shared UI

- [ ] Move pieces duplicated across page folders into shared components.

### 4. End-to-end scenario

One test that follows `ARCHITECTURE.md` "Main scenario":

- [ ] <step>
- [ ] <step>
- [ ] Rerun in every language.

### 5. Browser pass (tester subagent)

- [ ] Walk every screen as every role, in every language, at every breakpoint in `DESIGN.md`.
- [ ] Report anything that looks off: clipped text, misaligned columns, inconsistent spacing, missing states, untranslated strings, color used alone.
- [ ] Lead fixes every finding, then the tester checks again.

### 6. Rehearsal

- [ ] Three clean runs of the main scenario from reset, by hand, on the machine that will be used.
- [ ] Time each run; target <minutes>.
- [ ] Write `runbook.md`: start commands, the click path with what to say at each step, and what to do if something fails.

## Exit check

- All tests, lint and typecheck green on `main`.
- End-to-end scenario green in every language.
- Three timed rehearsals logged in `runbook.md`.
