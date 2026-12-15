# agent

A reusable agent workflow for my projects. Instead of rebuilding the rules every time, I point the coding agent at this repository:

> Read https://github.com/nguyenminh1301/agent and set up the agent workflow.

The agent follows [SETUP.md](SETUP.md): it inspects the project and asks me a few questions. Then it copies the files, fills in the project-specific parts and checks the result.

## What a project gets

| Piece | Files | What it does |
|-------|-------|--------------|
| Entry points | `AGENTS.md`, `CLAUDE.md` | Tell any agent which rules to read before which kind of work |
| Rules | `.agents/rules/*.md`, mirrored in `.claude/` | Scope, approvals, verification, naming, Git, workers and skills |
| Workspace | `.workspace/` | The agent's own folder for plans, progress, reports, scripts and scratch. Only its skeleton is tracked |
| Status page | `.workspace/progress/project-status.html` | One HTML page I open to see progress, spend, blockers, decisions waiting on me and unplanned work |
| Git policy | `.github/git-policy.json`, `scripts/check_git.py`, `pr-lint.yml` | `type(scope): subject` one-line commits, branch names, and no AI attribution, all enforced in CI |
| Repository checks | `scripts/check_repository.py`, `ci.yml` | Required files, identical rule mirrors, workspace ignore rules and leftover setup placeholders |
| Secret scan | `scripts/check_secrets.py` | Scans the whole Git history for key shapes and committed `.env` files |
| Docs skeleton | `docs/DESIGN.md`, `docs/MASTER_PLAN.md`, `CHANGELOG.md` | The binding design, the phase order and a changelog kept per change |

## How the workflow runs

- **Orchestrator and workers.** The session I talk to plans each phase, then hands implementation to workers: a Claude subagent by default, or Kiro or Codex. It reviews every diff itself, re-runs the checks and is the only one that commits.
- **Few, meaningful commits.**
  - One logical change per commit, one line each, no body, no trailers.
  - Branches come from `develop`, and each goes through a PR merged with a merge commit only when CI is green.
  - `develop` reaches `main` only when I say so, in batches.
- **No AI attribution** anywhere in the repository or on GitHub. This covers who made the work only: AI features in the product (an LLM, an MCP server, AI settings in the UI) are normal features and are documented like any other.
- **Money needs a yes.** Paid API requests, deploys and anything else that costs money are asked for one at a time, and the spend is recorded on the status page.
- **Secrets stay out.** Agents never read `.env`, and the secret scan runs before anything is published.
- **Evidence before "done".** A worker's report is a claim, so the orchestrator runs the checks and quotes the output.
- **Languages.** The agent chats with me in Vietnamese; everything in the repository is in English.
- **Skills.** The agent uses `superpowers` for brainstorming, plans, debugging, TDD and verification, `graphify` for codebase questions, and `humanizer` for prose.

## Layout

```
SETUP.md     the procedure the agent follows
template/    files copied into the project (placeholders like {{PROJECT_NAME}})
seed/        the private status page and progress file, copied into .workspace/progress/
```

## Requirements

- An agent tool that reads `AGENTS.md` or `CLAUDE.md`. It was built with Claude Code.
- `git`, the GitHub CLI `gh` and Python 3.10 or newer.
- The `superpowers`, `humanizer` and `graphify` skills installed in the agent tool.

## License

MIT
