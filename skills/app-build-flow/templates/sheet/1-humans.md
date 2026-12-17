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
| 2027-01-05 | T-03 | Account setup | 1. Create a hosting account.<br>2. Import the repo.<br>3. Keep the default build settings. | Every PR gets a preview link and every merge to main goes live. | To do |
| 2027-01-05 | T-02 | Setting | 1. Repo Settings > Rules > New branch ruleset.<br>2. Import `ruleset.json` from the build skill.<br>3. Save. | Main only takes PRs whose checks passed. | To do |
| 2027-01-06 | T-13 | Question | Question: should an edited post move back to the top of the feed? I built "no"; it's a one-line change. | Decides what friends see first. | To do |
