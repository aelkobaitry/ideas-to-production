# Tab 2: Tasks

The master list. Agents work it top-down by Order.

| Column | Values / rule |
| --- | --- |
| ID | `T-01`, `T-02`… Never reused. |
| Order | Number. New tasks slot in with decimals (`27.1`, `27.2`). |
| Title | Short, verb first |
| Description | What done looks like, in one to three sentences |
| Area | Dropdown: `Infra`, `Backend`, `Frontend`, `Design`, `Product` |
| Status | Dropdown: `To do`, `In progress`, `In review`, `Done` |
| Depends on | Comma-separated IDs |
| Branch or PR | PR link(s), "(merged)" once merged |
| Notes | Decisions, carry-overs for later tasks, what's waiting on whom |

## Typical v1 skeleton

| ID | Title | Area | Depends on |
| --- | --- | --- | --- |
| T-01 | Set up the repository (scaffold, lint, format, tests, README) | Infra | |
| T-02 | Add CI checks on every PR | Infra | T-01 |
| T-03 | Connect hosting (preview per PR, production on merge) | Infra | T-01 |
| T-04 | Set up the database (migrations in repo, env vars) | Infra | T-01 |
| T-05 | Decide the spec's open questions | Product | |
| T-06 | Approve the screen designs | Design | |
| T-07… | Schema tasks, one table group each | Backend | T-04, T-05 |
| … | Server logic (anything that needs a secret key) | Backend | schema tasks |
| … | App shell and navigation from the designs | Frontend | T-03, T-06 |
| … | End-to-end test harness in CI (one smoke flow) | Infra | app shell |
| … | Sign-up and sign-in | Frontend | shell, auth schema |
| … | One task per screen, in dependency order (each adds its e2e flow) | Frontend | shell + data + harness |
| T-n | Launch (production check + owner walkthrough) | Infra | everything |

The design-approval task blocks every frontend task. Mark tasks with tricky logic or state as **Hard** in Notes: they get a design note before code. The open-questions task blocks every schema task it touches.
