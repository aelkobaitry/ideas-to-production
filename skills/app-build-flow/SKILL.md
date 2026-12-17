---
name: app-build-flow
description: Take an app from idea to launch with AI agents doing the building. Use when someone wants to build a new app (or a big v1 of one) with Claude, asks to "start the build", "work the task sheet", "set up the build flow", or wants a coder agent and a reviewer agent to work a task list top-down with the humans deciding only what's theirs. Covers the spec, open questions, scope check, mockups, the master task sheet (Tasks, Humans, Suggestions queue, Bugs + ideas), repo rules and CI guardrails, the coder/reviewer loop, blockers, usage limits, weekly recaps and launch.
---

# App build flow

A repeatable way to build an app with agents. The humans decide **what** gets built and how it looks. The agents do the building, review each other, and only stop to ask when a decision or an account step is truly the humans'.

Everything runs from one **master task sheet**. Agents work it top-down. Humans steer it by editing it. The repo's `CLAUDE.md` holds the rules every agent follows.

## Roles

| Who | Does |
| --- | --- |
| **Humans** (the owner, plus any co-deciders) | Answer open questions and conventions, pick a design, approve or reject suggestions, add bugs and ideas, do account and settings steps (hosting, database, email sender, domains, secrets, branch rules), do the final launch walkthrough. |
| **Lead agent** (the session running this skill) | Owns the sheet, the working notes and `CLAUDE.md`, picks the next task, dispatches the coder and reviewer, merges, talks to the humans. |
| **Coder agent** (`agents/coder.md`) | Builds one task on a branch, with tests and screenshots, and opens the PR. Takes every review finding it agrees with. |
| **Reviewer agent** (`agents/reviewer.md`) | Reviews every PR, every round, until it approves. Never edits code. |

The lead can do the coding itself instead of dispatching a coder. The reviewer is always a separate agent with a fresh context, on **every** PR.

## The phases

Do them in order. Phases 1 to 4 usually take a day. Phase 5 is the long one.

### 1. Spec

Write a v1 spec doc (use `templates/spec.md`). Keep it to what a user can do, the screens, the data, and the rules. Give each capability acceptance criteria a test could check ("When a signed-out visitor opens a profile, they see its dishes and a Sign in to follow button"). End with an **Open questions** section: every choice the spec can't make alone.

### 2. Settle the open questions and conventions

For each open question, propose one pick with a one-line reason, plus the alternative. Ask the humans to choose (they can say "use all your picks"). Then update the spec: move each answer into the body and set Open questions to "None right now." Never edit the spec's decisions before they answer.

In the same message, ask the few **conventions** that would be expensive to change later: how code comments should read, anything they want or hate in code style, the UI's tone of voice. Their answers go straight into the app repo's `CLAUDE.md` (`templates/CLAUDE.md`).

### 3. Mockups and scope check

1. Make clickable mockups of the main screens (one artboard per screen, phone size first if it's a mobile-first app). Offer **two style directions** when the humans haven't named one, and let them pick. Record the chosen palette, fonts and screen list in `CLAUDE.md`.
2. Run the **scope check** (`templates/v1-basics.md`): compare every control in the mockups with the spec, and walk the v1 basics list (password reset, resending confirmation emails, finding people, who sends email, cleanup jobs, empty states…). Put each gap to the humans as one batch: in v1, out of scope, or later. This is what keeps "Suggestions" from piling up mid-build.

Every frontend task depends on the design-approval task.

### 4. Task sheet, repo, rules and setup

1. **Make the sheet** with the four tabs in `templates/sheet/` (headers, dropdowns and rules are in each file). Fill Tasks from the spec: infra first (repo, CI, hosting, database), then the decision and design-approval tasks, schema, server logic, app shell, **end-to-end test harness**, screens in dependency order, launch. One task = one PR a reviewer can read in one sitting. IDs `T-01`, `T-02`…; Order is a number so new tasks can slot in as `27.1`. Mark tasks with tricky logic or state as **Hard** in Notes.
2. **Make the repo** with a scaffold, lint, format, type checks, unit tests, a README that says how to run it, and `CLAUDE.md` from the template.
3. **Add CI** (`templates/github/ci.yml` is a Node starting point): lint, types, tests and build on every PR; add database and end-to-end jobs as soon as those exist.
4. **One setup session for the humans.** Pre-fill the Humans tab with every account and settings step the whole build will need (`templates/sheet/1-humans.md` has the checklist): hosting, database, branch rule, the email sender, secrets for scheduled jobs, domain or not, and optionally the reviewer GitHub app. Ask them to do it in one sitting, early. Connect hosting and database integrations **before** writing code that reads their environment variables, then read the names the integration actually set.
5. **Branch rule on `main`** (`templates/github/ruleset.json`): PR required, **0 approvals** (an owner can't approve their own PRs), CI checks required, no force push, no deletion. Only a repo admin can apply it.

While the humans' steps are pending, keep building: test migrations against a local database, keep deploy config in the repo.

### 5. The build loop

Repeat until the Tasks tab is done:

1. **Check Bugs + ideas** (between every task). For each `New` row: if it's clear, add a task (bugs before features where sensible), fill its Task ID, set Status `Added to tasks`. If it's unclear, write the question in "Questions from the agents", set Status `Question asked`, and tell the humans. Never build straight from this tab.
2. **Check Suggestions queue.** `Approved` rows become tasks; follow the humans' Note. `Rejected` rows are dropped. `Pending` rows wait.
3. **Pick the next task:** the lowest Order with Status `To do` whose "Depends on" are all `Done`. If the top task waits on the humans, skip to the next one that doesn't.
4. **Set it `In progress`**, branch `t-NN-short-name`.
5. **Hard tasks get a design note first.** The coder writes half a page (approach, data, edge cases, what it won't do) and the reviewer checks it before any code. Agreeing on the approach up front is far cheaper than rounds of review on code.
6. **Coder builds it** (`prompts/coder-task.md`): code, tests, local checks green. Screen tasks also add or extend their end-to-end flow and attach screenshots at phone and desktop width. PR opened with `templates/github/pr-body.md`.
7. **Reviewer reviews it** (`prompts/reviewer-task.md`). Verdict `APPROVE` or `CHANGES REQUESTED`, findings ranked P0 to P2 plus nits.
8. **Coder takes the findings**, pushes once per round. Re-run the reviewer on the new diff. Repeat until `APPROVE`.
   - **Round cap:** after 3 rounds, stop and look at why. If the findings keep moving (each fix exposes the next case), split the task or write the missing design note. If they hinge on a product rule, ask the humans. Don't grind past round 5.
   - Nice-to-haves the reviewer marks optional go in the task's Notes, or the Suggestions queue if they're new scope.
   - When the reviewer flags the same kind of problem a second time on any PR, add a one-line lesson to `CLAUDE.md`.
9. **Merge** when CI is green and the reviewer approved (squash). Check the deploy that runs on merge actually went out.
10. **Update the sheet:** Status `Done`, PR link, one-line Notes for anything a later task needs. Append to the working notes (`templates/working-notes.md`).
11. **Tell the humans only when it's worth it** (see Talking to the humans). Every milestone that touched screens includes the preview link and the screenshots, so taste feedback arrives while the screen is fresh, not after launch.

### 6. Launch

The last tasks are a production check of the live app and a Humans row for the owner's own signed-in walkthrough. The launch task stays `In progress` until they say it worked. Launch blockers (email sender, secrets, domain) should already be done from the setup session.

## Rules that keep it working

- **Status `Done` means no action is left** for anyone. A Humans row that still has an optional step isn't Done; drop optional steps instead of parking them.
- **Agents never build unapproved scope.** New ideas from agents go to the Suggestions queue as `Pending`. Only the humans approve.
- **Blockers don't stop the build.** Add a Humans row, notify, and carry on with the next task that doesn't depend on it.
- **Agents never do the humans' steps:** creating accounts, signing up on the live app, entering secrets, changing repo or hosting settings, buying a domain. Write the steps; they do them. No secret ever goes in chat, the sheet, or the repo.
- **Defaults over questions.** When a detail isn't settled and is easy to change later, pick the reasonable default, write it in the working notes and the PR, and keep going. Ask only when the answer changes what users see, costs money, or can't be undone.
- **Rules live in `CLAUDE.md`,** not only in the lead's notes, so every coder and reviewer gets them.
- **Secrets stay server-side.** Never give a secret key a name the frontend bundler exposes.

## Talking to the humans

- One message per milestone (a group of tasks merged, something live to try), blocker, or question. Never per task, never progress chatter.
- Lead with what they need to do, or say nothing is needed.
- Each Humans row: "What's needed" as short numbered steps, one action per line, any question last on its own line starting `Question:`. "Why it matters" in one or two sentences.

## Usage limits and long runs

The build runs for hours or days and will hit usage limits. It should stop cleanly and pick up by itself.

- Keep the working notes current after every merge and before every long step. They are the only memory a resumed session has.
- Don't start a merge or a migration you can't finish; finish it or leave the branch untouched.
- On resume: read the working notes, `CLAUDE.md`, the sheet (all four tabs), and open PRs, then continue from the first unfinished step. Re-run a review that was cut off.
- If the platform offers scheduled or resumed runs, set one so the build continues at the next reset without a human prompt.

## Optional upgrades

- **Reviewer visible on GitHub.** Install the Claude GitHub app and add the review workflow (`/install-github-app` in Claude Code, or `anthropics/claude-code-action` with a review prompt) so every PR also gets a review posted on GitHub. It needs a Claude API key or subscription token saved as a repo secret, which is the humans' step. The in-session reviewer still gates merges.
- **A database per preview.** With database branching (for example Supabase preview branches with the Vercel integration), every PR's preview link gets its own database, so the humans can click through a PR without touching production data. Check the provider's pricing first.
- **Two tasks at once.** When the next two tasks share no dependencies and touch different areas, run two coders in separate git worktrees, each with its own reviewer. Merge one at a time and rebase the other. It finishes faster but uses usage limits about twice as fast, so turn it off when limits are tight.
- **Hooks.** A pre-commit hook that runs the formatter and a secret scan saves review rounds on noise.

## Weekly recap (optional)

Schedule a weekly run with `prompts/weekly-recap.md`: it reads the sheet and posts what merged, what's next, and what waits on the humans.

## If there's no spreadsheet connector

Keep the four tabs as Markdown tables in `docs/build/` in the repo (one file per tab) with the same headers. Humans edit them through PRs or the web editor.

## Files

- `templates/spec.md`: v1 spec outline
- `templates/v1-basics.md`: scope check before making tasks
- `templates/CLAUDE.md`: the app repo's rules for agents
- `templates/sheet/*.md`: the four tabs (headers, dropdown values, rules, example rows)
- `templates/working-notes.md`: lead agent's running notes
- `templates/github/ci.yml`, `ruleset.json`, `pr-body.md`: repo guardrails
- `prompts/coder-task.md`, `prompts/reviewer-task.md`: messages the lead sends per task / per review round
- `prompts/weekly-recap.md`: weekly recap routine
- `../../agents/coder.md`, `../../agents/reviewer.md`: the subagent definitions (Claude Code plugin format)
