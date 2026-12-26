# ideas-to-production

A Claude skill for building an app from idea to launch with agents. The humans decide what gets built and how it looks; a coder agent and a reviewer agent work a shared task sheet top-down, every PR gets reviewed until it's approved, and anything only a human can do lands on a list with a notification.

## The flow in one screen

1. **Spec** with acceptance criteria and an Open questions section.
2. **Settle the open questions and conventions:** the agent proposes a pick for each, the humans choose; conventions go into the app repo's CLAUDE.md.
3. **Mockups and a scope check** against a list of v1 basics, so gaps get decided before the build.
4. **Task sheet** with four tabs (Humans, Tasks, Suggestions queue, Bugs + ideas), a **repo** with CI, and a **branch rule** on `main` (PR required, CI required, no force push).
5. **Build loop:** check Bugs + ideas → pick the next task whose dependencies are done → coder builds it with tests → reviewer reviews → coder fixes → repeat until approved → merge on green CI → update the sheet and notes.
6. **Launch:** end-to-end tests, a production check, and the owner's own walkthrough. That's release 1.
7. **Releases:** `main` deploys a test site; the owner publishes a release (1, 1.1, … 2 for major changes) and it goes live once its tests pass.

At most two tasks run at once, one feature or fix per PR, no flags without asking, and tests are deterministic. Agents never build unapproved scope, never do account or settings steps, and keep going on other tasks while something waits on a human. The build stops cleanly at usage limits and resumes from its working notes.

## What's in here

```
.claude-plugin/          plugin + marketplace manifests (Claude Code)
agents/coder.md          coder subagent
agents/reviewer.md       reviewer subagent (read-only)
skills/ideas-to-production/
  SKILL.md               the flow
  templates/spec.md      v1 spec outline
  templates/v1-basics.md scope check before making tasks
  templates/CLAUDE.md    the app repo's rules for agents
  templates/sheet/       the four sheet tabs: headers, dropdowns, rules, examples
  templates/working-notes.md
  templates/github/      ci.yml, ruleset.json, production-ruleset.json, pr-body.md
  prompts/               coder-task.md, reviewer-task.md, weekly-recap.md
```

## Install

**Claude Code (plugin):**

```
/plugin marketplace add <owner>/ideas-to-production
/plugin install ideas-to-production@ideas-to-production
```

**Claude Code (just the skill):** copy `skills/ideas-to-production/` into `~/.claude/skills/` (or a project's `.claude/skills/`), and `agents/*.md` into `~/.claude/agents/`.

**claude.ai:** upload `skills/ideas-to-production/SKILL.md` as a skill (Settings > Capabilities > Skills). The templates and agent prompts it points to are in this repo; paste them in when the skill asks for them.

## Use it

Ask Claude something like "Let's build a habit tracker that friends can share. Use ideas-to-production." It starts with the spec and open questions. Once the sheet and repo exist: "Start the build."

Works best with a spreadsheet connector (Google Sheets) and GitHub access. Without a spreadsheet connector, the four tabs live as Markdown tables in `docs/build/` in the app's repo.
