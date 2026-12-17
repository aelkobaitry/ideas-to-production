# Tab 4: Bugs + ideas

The humans' inbox to the agents. Agents check it between every task.

Row 1 (merged across, italic): "Add bugs and ideas here. The build agents check this tab between tasks, ask questions in the Questions column if anything is unclear, then add each one to the Tasks tab and fill in its Task ID."

Row 2 headers:

| Column | Values / rule |
| --- | --- |
| Date | Day added |
| Added by | Person |
| Type | Dropdown: `Bug`, `Idea` |
| What's the bug or idea? | Free text |
| Questions from the agents | Agents write here when the row is unclear |
| Status | Dropdown: `New`, `Question asked`, `Added to tasks` |
| Task ID | Filled by the agent once it's a task |

Agent rule: clear `New` row → add to Tasks (bugs ahead of features where sensible), fill Task ID, Status `Added to tasks`. Unclear → write the question, Status `Question asked`, notify the humans. When they answer in the row, set it back to `New` or add the task. Never build straight from this tab.
