# Message the lead sends the coder (per task)

Fill in the angle brackets.

> Build task <T-NN>: <title>.
>
> Task row: <Description> · Depends on: <ids> · Notes: <notes>
> Spec sections: <names or paste>
> Design: <mockup screen name / link, or "none (backend)">
> Repo: <path to clone>, branch `t-NN-short-name` from main.
> Read first: CLAUDE.md in the repo, then <working notes path>.
> Hard task: <yes/no>. If yes, write the design note first and stop for review before coding.
>
> Build it with tests (screens: add the e2e flow and phone + desktop screenshots), run every CI check locally, open the PR with the PR body template, and report back: PR link, checks, defaults you picked, notes for later tasks, suggestions, blockers. Don't merge, don't change any settings, don't message the humans.

## Fix round

> Review round <n> on PR #<num> came back CHANGES REQUESTED. Findings:
> <paste the reviewer's output>
> Fix them as the coder guide says, push once, re-run the checks, and report what you changed and anything you didn't take (with the reason).
