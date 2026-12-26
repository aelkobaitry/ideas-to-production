# Tab 1: Humans (put it first)

Name it after the people, e.g. "For Sam + Alex". Blockers and questions for the humans. Every new row is also sent to them as a notification.

| Column | Values / rule |
| --- | --- |
| Date | Day the row was added |
| Task ID | The task it blocks or belongs to (`T-04`), or blank |
| Type | `Account setup`, `Setting`, `Question`, `Decision`, `Launch check` |
| What's needed | Short numbered steps, one action per line (line breaks in the cell). Any question goes last on its own line, starting `Question:`. No menu-path detail unless needed. |
| Why it matters | One or two sentences |
| Status | Dropdown: `To do`, `Waiting on owner`, `Done`. `Done` only when no action is left. |

Formatting: bold frozen header row, wrap text, top align, "What's needed" about 480px wide. Data rows not bold.

## Example rows

| Date | Task ID | Type | What's needed | Why it matters | Status |
| --- | --- | --- | --- | --- | --- |
| 2027-01-05 | T-03 | Account setup | 1. Create a hosting account.<br>2. Import the repo.<br>3. Set the production branch to `production`. | Every merge to main updates the test site; the live app changes only when you publish a release. | To do |
| 2027-01-05 | T-02 | Setting | 1. Repo Settings > Rules > New branch ruleset.<br>2. Import `ruleset.json` from the build skill.<br>3. Save. | Main only takes PRs whose checks passed. | To do |
| 2027-01-06 | T-13 | Question | Question: should an edited post move back to the top of the feed? I built "no"; it's a one-line change. | Decides what friends see first. | To do |

## Setup checklist (pre-fill these rows when the sheet is made)

Ask the humans to do them in one sitting, early. Each becomes a row with numbered steps.

1. Hosting account, import the repo. `main` deploys the test site; the live app tracks a `production` branch.
2. Two database projects, live and test, each connected to hosting for its own environment only, and each deploying migrations from its own branch.
3. Branch rules: `ruleset.json` on `main`, `production-ruleset.json` on `production`.
4. Who sends the app's email (built-in sender limits, custom SMTP, or a domain with a mail service). Without it, sign-up confirmations and resets may not reach anyone outside the team.
5. Secrets for scheduled jobs (e.g. a cron secret) and any server-only API keys, entered in the hosting settings.
6. Domain: buy one now, later, or launch on the host's free address.
7. A test account the humans create on the live app, if they want agents to check signed-in flows on production (credentials stay with the humans or a password manager, never in chat).
8. Optional: Claude GitHub app + review workflow secret, database branching for previews.
