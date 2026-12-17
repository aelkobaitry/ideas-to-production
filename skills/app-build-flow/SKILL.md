---
name: app-build-flow
description: Take an app from idea to launch with AI agents doing the building. Use when someone wants to build a new app (or a big v1 of one) with Claude, asks to "start the build", "work the task sheet", "set up the build flow", or wants a coder agent and a reviewer agent to work a task list top-down with the humans deciding only what's theirs. Covers the spec, open questions, mockups, the master task sheet (Tasks, Humans, Suggestions queue, Bugs + ideas), repo and CI guardrails, the coder/reviewer loop, blockers, usage limits, weekly recaps and launch.
---

# App build flow

A repeatable way to build an app with agents. The humans decide **what** gets built and how it looks. The agents do the building, review each other, and only stop to ask when a decision or an account step is truly the humans'.

Everything runs from one **master task sheet**. Agents work it top-down. Humans steer it by editing it.

## Roles

| Who | Does |
| --- | --- |
| **Humans** (the owner, plus any co-deciders) | Answer open questions, pick a design, approve or reject suggestions, add bugs and ideas, do account and settings steps (hosting, database, domains, secrets, branch rules), do the final launch walkthrough. |
| **Lead agent** (the session running this skill) | Owns the sheet and the working notes, picks the next task, dispatches the coder and reviewer, merges, talks to the humans. |
| **Coder agent** (`agents/coder.md`) | Builds one task on a branch, with tests, and opens the PR. Takes every review finding it agrees with. |
| **Reviewer agent** (`agents/reviewer.md`) | Reviews every PR, every round, until it approves. Never edits code. |

The lead can do the coding itself instead of dispatching a coder. The reviewer is always a separate agent with a fresh context, on **every** PR.

## The phases

Do them in order. Phases 1 to 4 usually take a day. Phase 5 is the long one.

### 1. Spec

Write a v1 spec doc (use `templates/spec.md`). Keep it to what a user can do, the screens, the data, and the rules. End it with an **Open questions** section: every choice the spec can't make alone.

### 2. Settle the open questions

For each open question, propose one pick with a one-line reason, plus the alternative. Ask the humans to choose (they can say "use all your picks"). Then update the spec: move each answer into the body and set Open questions to "None right now." Never edit the spec's decisions before they answer.

### 3. Mockups

Before any screen code, make clickable mockups of the main screens (one artboard per screen, phone size first if it's a mobile-first app). Offer **two style directions** when the humans haven't named one, and let them pick. Record the chosen palette, fonts and screen list in the working notes. Every frontend task depends on the design-approval task.

### 4. Task sheet, repo and guardrails

1. **Make the sheet** with the four tabs in `templates/sheet/` (headers, dropdowns and rules are in each file). Fill Tasks from the spec: infra first (repo, CI, hosting, database), then the decision and design-approval tasks, schema, server logic, screens in dependency order, end-to-end tests, launch. One task = one PR a reviewer can read in one sitting. IDs `T-01`, `T-02`…; Order is a number so new tasks can slot in as `27.1`.
2. **Make the repo** with a scaffold, lint, format, type checks, unit tests and a README that says how to run it.
3. **Add CI** (`templates/github/ci.yml` is a Node starting point): lint, types, tests and build on every PR; add database and end-to-end jobs when those exist.
4. **Branch rule on `main`** (`templates/github/ruleset.json`): PR required, **0 approvals** (an owner can't approve their own PRs and the reviewer agent isn't a GitHub user), CI checks required, no force push, no deletion. Only a repo admin can apply it, so it goes on the Humans tab with the exact steps.
5. **Hosting and database accounts** are the humans' to create (they open in their name and hold secrets). Put each as a Humans row with numbered steps. Meanwhile, keep building: test migrations against a local Postgres, keep deploy config in the repo.

### 5. The build loop

Repeat until the Tasks tab is done:

1. **Check Bugs + ideas** (between every task). For each `New` row: if it's clear, add a task (bugs before features where sensible), fill its Task ID, set Status `Added to tasks`. If it's unclear, write the question in "Questions from the agents", set Status `Question asked`, and tell the humans. Never build straight from this tab.
2. **Check Suggestions queue.** `Approved` rows become tasks; follow the humans' Note. `Rejected` rows are dropped. `Pending` rows wait.
3. **Pick the next task:** the lowest Order with Status `To do` whose "Depends on" are all `Done`. If the top task waits on the humans, skip to the next one that doesn't.
4. **Set it `In progress`**, branch `t-NN-short-name`.
5. **Coder builds it** (`prompts/coder-task.md` is the dispatch message): code, tests, local checks green, PR opened with `templates/github/pr-body.md`.
6. **Reviewer reviews it** (`prompts/reviewer-task.md`). Verdict `APPROVE` or `CHANGES REQUESTED`, findings ranked P0 to P2 plus nits.
7. **Coder takes the findings**, pushes once per round. Re-run the reviewer on the new diff. Repeat until `APPROVE`. Nice-to-haves the reviewer marks optional go in the task's Notes, or the Suggestions queue if they're new scope.
8. **Merge** when CI is green and the reviewer approved (squash). Check the deploy if one runs on merge.
9. **Update the sheet:** Status `Done`, PR link, one-line Notes for anything a later task needs. Append to the working notes (`templates/working-notes.md`).
10. **Tell the humans only when it's worth it** (see Talking to the humans).

### 6. Launch

The last tasks are end-to-end tests in CI, a production check of the live app, and a Humans row for the owner's own signed-in walkthrough. The launch task stays `In progress` until they say it worked.

## Rules that keep it working

- **Status `Done` means no action is left** for anyone. A Humans row that still has an optional step isn't Done; drop optional steps instead of parking them.
- **Agents never build unapproved scope.** New ideas from agents go to the Suggestions queue as `Pending`. Only the humans approve.
- **Blockers don't stop the build.** Add a Humans row, notify, and carry on with the next task that doesn't depend on it.
- **Agents never do the humans' steps:** creating accounts, signing up on the live app, entering secrets, changing repo or hosting settings, buying a domain. Write the steps; they do them. No secret ever goes in chat, the sheet, or the repo.
- **Defaults over questions.** When a detail isn't settled and is easy to change later, pick the reasonable default, write it in the working notes and the PR, and keep going. Ask only when the answer changes what users see, costs money, or can't be undone.
- **Code comments** only carry context the code can't show, one or two lines at most.
- **Secrets stay server-side.** Never give a secret key a name the frontend bundler exposes.

## Talking to the humans

- One message per milestone (a group of tasks merged, something live to try), blocker, or question. Never per task, never progress chatter.
- Lead with what they need to do, or say nothing is needed.
- Each Humans row: "What's needed" as short numbered steps, one action per line, any question last on its own line starting `Question:`. "Why it matters" in one or two sentences.

## Usage limits and long runs

The build runs for hours or days and will hit usage limits. It should stop cleanly and pick up by itself.

- Keep the working notes current after every merge and before every long step. They are the only memory a resumed session has.
- Don't start a merge or a migration you can't finish; finish it or leave the branch untouched.
- On resume: read the working notes, the sheet (all four tabs), and open PRs, then continue from the first unfinished step. Re-run a review that was cut off.
- If the platform offers scheduled or resumed runs, set one so the build continues at the next reset without a human prompt.

## Weekly recap (optional)

Schedule a weekly run with `prompts/weekly-recap.md`: it reads the sheet and posts what merged, what's next, and what waits on the humans.

## If there's no spreadsheet connector

Keep the four tabs as Markdown tables in `docs/build/` in the repo (one file per tab) with the same headers. Humans edit them through PRs or the web editor.

## Files

- `templates/spec.md`: v1 spec outline
- `templates/sheet/*.md`: the four tabs (headers, dropdown values, rules, example rows)
- `templates/working-notes.md`: lead agent's running notes
- `templates/github/ci.yml`, `ruleset.json`, `pr-body.md`: repo guardrails
- `prompts/coder-task.md`, `prompts/reviewer-task.md`: messages the lead sends per task / per review round
- `prompts/weekly-recap.md`: weekly recap routine
- `../../agents/coder.md`, `../../agents/reviewer.md`: the subagent definitions (Claude Code plugin format)
