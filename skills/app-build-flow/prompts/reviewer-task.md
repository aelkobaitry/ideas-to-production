# Message the lead sends the reviewer (every PR, every round)

Start a fresh reviewer each round so it reads the diff with clean eyes.

> Review PR #<num> for task <T-NN>: <title>. Round <n>.
>
> Branch: `<branch>` in <repo path>. Diff against main.
> Task row: <Description> · Notes: <notes>
> Spec sections: <names or paste>
> Design: <mockup screen / link, or "none">
> Previous findings (round <n-1>): <paste, or "first round">
> Reviewing: <code | design note>
>
> Review it with the reviewer guide and return the verdict block. Don't edit, push or comment on GitHub.

The lead merges only after `Verdict: APPROVE` on the latest commit and green CI. If a review is cut off (usage limit, crash), run it again; never merge on a partial review.

After round 3 the lead stops and decides: split the task, write the missing design note, or ask the humans. See the round cap in SKILL.md.
