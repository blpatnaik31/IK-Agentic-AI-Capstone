# Agentic AI capstone projects

Course briefs and sample inputs for four multi-agent projects, plus n8n workflows for Mira.
No build or tests.

## Where things are
| Path | Contents |
|---|---|
| `README.md` | All four briefs: agents, capabilities, deliverables. Read the relevant one |
| `CalendarMate/Resources/` | Evaluation inputs |
| `Sales Genie/Resources/` | CRM export, product catalog, inquiry emails, evaluation inputs |
| `PRD Genie/Resources/` | PRD template, transcripts, brief, notes, evaluation inputs |
| `Mira_AI-Powered Project Intelligence Assistant/Resources/` | Timeline, risks, task board |
| `project-4-mira/` | Mira's n8n workflow exports (JSON); `n8n-mira-v3-intake-router.json` combines intake and router |

## Rules
- Quote paths: folder names contain spaces. `README.md` writes `SalesGenie`; the folder is
  `Sales Genie`.
- Ground each project's output in its own `Resources/` files; don't invent data.
- Keep the deliberate test cases, such as blocked task T024 and the out-of-stock desk.
- PDFs and `.claude/` are ignored by git; don't force-add them.
- This repo is public: never commit OAuth credentials, API keys or real personal data.

## Git
- Run `git fetch` first; branch from `origin/main`.
- Stage files by name. Commit, push, open a PR or merge only when asked. Never force-push.

## Keep sessions small
- One project per session. Open only the files that project needs.
