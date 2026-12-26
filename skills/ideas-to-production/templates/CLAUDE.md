# <App name>: rules for agents

Every agent reads this before working in the repo. The lead agent adds to it whenever the humans set a rule or a decision changes how code is written. Keep it under two screens: link to the spec and README for detail.

## Product
- Spec: <link>. Chosen design: <link>, style: <name>.
- Decisions that shape code: <e.g. one decision per line, as the spec states it>

## Conventions (asked of the humans at the start)
- Code comments: only context the code can't show, one or two lines at most.
- Naming, folder layout, state management, styling approach: <answers>
- Copy and tone in the UI: <answers>

## Architecture
- Front end: <stack>. Server functions in `<dir>`; shared server code in `<dir>`.
- Database: migrations in `<dir>`, tested by `<command>`. Access rules live in the database, not only in the UI.
- Secrets: server-side only. Never give one a name the frontend bundler exposes.

## How we work
- One feature or fix per PR; small related changes together only when splitting adds nothing.
- Never add a feature flag, preview switch or test-only page to the app without the humans' yes. Nothing test-only ships to production.
- Tests are deterministic: seed randomness, no real-time waits.
- `main` deploys the test site; `production` is live and moves only on a published release (1, 1.1, …).

## Checks
- Run before every PR: `<format>`, `<lint>`, `<typecheck>`, `<test>`, `<build>`, `<db tests>`, `<e2e>`.
- Every screen PR adds or updates its end-to-end flow and attaches screenshots.

## Lessons from review
One line each, added when the reviewer flags the same kind of problem twice.
- <e.g. paging must count rows read, not page size>
