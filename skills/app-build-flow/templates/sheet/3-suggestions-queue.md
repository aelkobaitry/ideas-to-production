# Tab 3: Suggestions queue

Ideas from the agents wait here. Agents never build from this tab; an approved row becomes a task.

Row 1 (merged across, italic): "Ideas from the build agents wait here for review. Set Status to Approved or Rejected and add a note if you want; the agents follow that note. The build agent adds each approved item to the Tasks tab."

Row 2 headers:

| Column | Values / rule |
| --- | --- |
| Date | Day suggested |
| Suggested by | `Build agent`, `Reviewer agent`, or a person |
| Title | Short |
| Why | What's missing or risky, and roughly how big the work is |
| Status | Dropdown: `Pending`, `Approved`, `Rejected`. New rows go in as `Pending`. Any co-decider can approve. |
| Note | Left empty by agents. The humans' note on how to do it; agents follow it. |

When a row is Approved: add the task (Order where it fits), and put its Task ID in the task's Notes with "from Suggestions queue".
