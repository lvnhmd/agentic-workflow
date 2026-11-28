---
description: Run only this ticket's end-to-end specs in a visible browser so a person can watch them, then wait for their OK before anything is committed.
argument-hint: [spec ...] [--ui]
---

Load the `workflow-contract` skill first if it isn't loaded in this session yet: its rules apply to every step below.

A green suite proves the test passes. It doesn't prove the test checks what the ticket asked for. Here a
person watches the ticket's own e2e specs run in a real browser and confirms the behaviour before it's
committed. **This command never commits, stages or pushes.**

**Arguments:** $ARGUMENTS

- `spec ...`: run these spec files instead of detecting them.
- `--ui`: open the test runner's interactive UI (Playwright `--ui`) instead of a headed run. Use it to
  step through each action and inspect the page at every step.

Config, from `aw-config <KEY>`:

| Key | Meaning | Default when empty |
| --- | --- | --- |
| `E2E_CMD` | How the project runs e2e specs. Spec paths and flags are appended. Point it at the project's wrapper when e2e needs setup (a test database, env isolation) | `npx playwright test` |
| `E2E_DIR` | Where the e2e specs live | `e2e` |

## 1. Find this ticket's specs

Unless spec files were passed, take every spec under `E2E_DIR` that this branch added or changed,
committed or not:

```bash
DIR="$(aw-config E2E_DIR)"; DIR="${DIR:-e2e}"
BASE="$(git merge-base HEAD "origin/$(aw-config DEFAULT_BRANCH)")"
{ git diff --name-only --diff-filter=AMR "$BASE" -- "$DIR"; git ls-files --others --exclude-standard -- "$DIR"; } \
  | grep -E '\.(spec|test)\.(ts|tsx|js|mjs|cjs)$' | sort -u
```

- **None found:** stop. Say which acceptance criteria are user-facing and that none of them has an e2e
  spec yet. Offer to write one first (red, then green), or ask which existing spec to watch. Don't go
  looking for unrelated specs to run instead.
- **Found:** list them. Under each, give one line naming the acceptance criterion it covers.
  A spec that covers no criterion gets flagged, not silently run.

## 2. Check it can run where the person can see it

- A headed browser needs a display. If this session can't show one (a remote or CI shell), say so, and
  run headless with the HTML report and traces on instead (`--reporter=html --trace=on`). Then give the
  report path the person opens themselves.
- If `E2E_CMD` is empty and the repo has its own e2e wrapper script (in `package.json` or
  `scripts/`), point it out and suggest setting `E2E_CMD`. Don't guess at it.

## 3. Run them, visibly

```bash
CMD="$(aw-config E2E_CMD)"; CMD="${CMD:-npx playwright test}"
$CMD --headed <specs>        # or: $CMD --ui <specs>   with --ui
```

Before it starts, tell the person what's about to happen, e.g. "A browser will open and run 3 tests:
the landing page has no testimonials, then both template routes return 404." Don't stack retries or
`--repeat-each` here: this run is for watching, not for flakiness hunting.

## 4. Report

- Pass or fail for each test, in plain words, next to the acceptance criterion it covers.
- Where the report, traces, screenshots and videos were written.
- On a failure: the first failing assertion and the most likely reason. **Don't change any code yet.**
  Ask whether it's the test or the behaviour that's wrong.

## 5. The person's OK

Ask: "Did the browser show what the ticket asks for? (yes / not yet, and what's off)"

- **Yes:** add a line to `SESSION.md` under Progress:
  `- E2E watched <YYYY-MM-DD>: <specs>. Confirmed by the user.`
  Then say the branch is ready for `/pr`, or for `/push`.
- **Not yet:** record what's off under Open Questions in `SESSION.md`, fix it test-first, then run
  `/watch-e2e` again. Nothing is committed in between because of this command.
