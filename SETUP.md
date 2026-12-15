# SETUP - install the agent workflow into a project

You are an agent. The owner pointed you at this repository and asked you to set up the agent workflow in their project (the **target**). Follow these steps in order. Do not commit anything to this kit repository.

## 0. Get the kit

If this repository is not on disk, clone it to a scratch directory outside the target:

```bash
git clone --depth 1 https://github.com/nguyenminh1301/agent.git <scratch>/agent-kit
```

`template/` holds files copied into the target. `seed/` holds the owner's private progress files, copied into the target's ignored `.workspace/progress/`.

## 1. Inspect the target before asking anything

- Is it a Git repository? Which remote, which branches (`main`, `develop`)? Is the working tree clean?
- Which files already exist: `AGENTS.md`, `CLAUDE.md`, `.agents/`, `.claude/`, `.github/`, `CHANGELOG.md`, `.gitignore`, `docs/`, `.workspace/`, `LICENSE`?
- The stack: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` and so on, with their real test, lint, typecheck and build commands.
- The top-level code areas, which become commit scopes.
- Paid services the code talks to (API keys named in `.env.example` or config). Never open `.env`.

## 2. Ask the owner, once, in one batch

Ask in the owner's language (default Vietnamese) with options, recommended option first. Skip any question the target already answers.

1. Project name and a one-line description.
2. Chat language with the owner (default: Vietnamese). Repository text is always English.
3. Commit scopes: propose them from the code areas; always keep `deps`, `common` and `ci`.
4. Paid services: for each one, what needs approval and its spending ceiling. Default: every paid API request, every deploy and every action that costs money needs a yes first.
5. Worker tool: **Claude subagent** (default), Kiro CLI, Codex CLI or no worker.
6. What deploys from `main` (Render, Vercel, Fly or nothing) and the deadline, if any.
7. If there is no GitHub repository: its name, and whether it should be private (default) or public.

## 3. Copy the template

Copy every file in `template/` into the target, keeping paths. Never overwrite an existing file blindly:

- `AGENTS.md` / `CLAUDE.md`: if they exist, keep the project-specific lines and add the kit's lines.
- `.gitignore`: append `template/gitignore.append` (skip lines already there), then delete `gitignore.append` from the target.
- `CHANGELOG.md`, `README.md`, `docs/*`, `LICENSE`: keep the existing ones; add only the missing sections (`## Unreleased`).
- `.github/workflows/*`: if CI already exists, add the repository and secret checks as steps instead of replacing it.

Then mirror: `.claude/rules/` and `.claude/skills/` must be byte-identical copies of `.agents/rules/` and `.agents/skills/`.

Copy `seed/progress/*` into the target's `.workspace/progress/` (ignored by Git).

## 4. Fill every placeholder

`scripts/check_repository.py` fails on any `{{UPPER_CASE}}` left behind.

| Placeholder | Fill with |
|-------------|-----------|
| `{{PROJECT_NAME}}` | Project name |
| `{{PROJECT_ONE_LINE}}` | One sentence: what it is and who it is for |
| `{{OWNER_LANGUAGE}}` | For example `Vietnamese` |
| `{{UNPLANNED_LABEL}}` | Label of the unplanned-work phase, in the owner's language (Vietnamese: `Phát sinh (ngoài kế hoạch)`) |
| `{{PAID_ACTIONS_TABLE}}` | Rows `\| Action \| Why \|`, one per paid service; write `\| None yet \| Add a row before the first paid action \|` if none |
| `{{VERIFY_TABLE_ROWS}}` | Rows `\| Changed area \| commands \|` with the real commands, for example `\| Source, tests or dependencies \| \`npm ci\`, \`npm run typecheck\`, \`npm test\`, \`npm run lint\` \|` |
| `{{SCOPES_INLINE}}` | The scopes as `` `api` · `web` · `deps` · `common` · `ci` `` |
| `{{SCOPE_1}}`, `{{SCOPE_2}}` in `.github/git-policy.json` | Replace with the full scope list |
| `{{WORKER_TOOL}}` | For example `a Claude subagent` |
| `{{WORKER_INVOCATION}}` | The matching block below |
| `{{DEPLOY_NOTE}}` | For example `, because Render deploys main`, or empty |
| `{{EXTRA_SKILLS_ROWS}}` | Extra skill rows the owner uses, or delete the line |
| `{{CI_JOB_NAME}}`, `{{CI_STACK_STEPS}}` in `ci.yml` | Job name and the stack's setup, install, typecheck, lint, test and build steps. Pin every action to a commit SHA with the version in a comment |
| `{{SETUP_DATE}}`, `{{DEADLINE}}` in the seed files | Today, and the deadline or empty |

In `scripts/check_repository.py`, put the stack's must-exist files in `STACK_FILES`. In `scripts/check_secrets.py`, add key shapes for the project's own providers.

### Worker invocation blocks

**Claude subagent (default)**

```markdown
Dispatch the worker with the agent tool's subagent (general-purpose type), giving it the full prompt from `.workspace/tmp/workers/<task-name>_prompt.md`. Run long tasks in the background and wait for the completion notice instead of polling. The subagent reads the same rules as the orchestrator.
```

**Kiro CLI**

````markdown
Run from the repository root, in the background, with the prompt in a file:

```bash
kiro-cli chat --no-interactive --trust-all-tools \
  "$(cat .workspace/tmp/workers/<task-name>_prompt.md)" \
  > .workspace/tmp/workers/<task-name>.log 2>&1
```

Do not pass `--model`: the default automatic model selection is used. Wait with a loop on `pgrep -f "kiro-cli chat"`, not with repeated short sleeps.
````

**Codex CLI**

````markdown
```bash
codex exec --full-auto "$(cat .workspace/tmp/workers/<task-name>_prompt.md)" \
  > .workspace/tmp/workers/<task-name>.log 2>&1
```
````

Check the flags with `codex exec --help` first.

**No worker**: replace the Roles and Worker invocation sections with "The orchestrator implements every task itself and still follows the review gate on its own diff."

## 5. Branches and GitHub

- New repository:
  - Commit the setup as the first commit on `main`: `chore(common): set up the agent workflow`.
  - Create `develop` from `main`, push both and make `develop` the default branch.
  - Create the GitHub repository with the visibility the owner chose.
- Existing repository:
  - Create `develop` from `main` if it is missing, with the owner's OK.
  - Branch `chore/common/set-up-agent-workflow` from `develop` and open a PR to `develop`.
  - Merge it with a merge commit once CI is green.
- Never add AI attribution to commits or PRs (`base.md` §6), even if the tool's default asks for it. The rule covers authorship only; it never limits the product's own AI features, its UI copy or its design system.

## 6. Skills

Check that the agent tool has these skills: `superpowers` (brainstorming, writing-plans, systematic-debugging, test-driven-development, verification-before-completion, requesting-code-review), `humanizer` and `graphify`.

- Tell the owner which ones are missing. Installing them is the owner's job.
- For a target that already has code, offer to build the graph with `/graphify .`.

## 7. Verify and report

```bash
python3 scripts/check_repository.py
python3 scripts/check_git.py --range origin/develop..HEAD   # or --title "chore(common): set up the agent workflow"
python3 scripts/check_secrets.py
```

All three must pass. Then report to the owner, in their language:

- what was installed;
- what was merged into existing files;
- the decisions taken;
- missing skills;
- the link to `.workspace/progress/project-status.html`;
- the next step: fill `docs/DESIGN.md` and `docs/MASTER_PLAN.md` together.
