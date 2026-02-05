# Repository Guidelines

## Way of Working

### Workflow Overview (Aligned Steps)
0. Preflight: be on `main`, read `AGENTS.md`, and ensure required setup exists.
1. New Session Startup: check local status and active worktrees.
2. Task Claiming: pick exactly one WI or mark it Blocked.
3. Worktree Creation: create a worktree and branch for the WI.
4. Implementation: work only inside that worktree and scope to the WI.
5. Verification: satisfy the Definition of Done.
6. Merge and Status Update: merge into `main` and update `docs/prd/STATUS.md`.
7. Cleanup: remove the worktree and delete the branch.

### Step 0: Preflight
1. Ensure you are on `main` and up to date (fetch/pull latest).
2. Confirm `git status` is clean before claiming a WI.
3. Read this file end-to-end before making changes.
4. If this is the first time on this machine, complete One-Time Setup.

### Step 1: New Session Startup
1. Open `docs/prd/STATUS.md` and review Done, In Progress, and Blocked.
2. Run `git worktree list` and `git branch` to identify active work.
3. If `docs/prd/STATUS.md` is missing, recreate it from the template.
4. If another worktree already owns the task, do not proceed.
5. If `STATUS.md` and git disagree, trust git and resolve the mismatch before continuing.

### Step 2: Task Claiming
1. Confirm the WI is not already In Progress and has no active worktree.
2. Move exactly one WI to In Progress and add owner, branch, and worktree info.
3. If dependencies are missing, move the WI to Blocked and note the dependency.
4. If no implementation plan exists for the WI, create one with the `create-plan` skill before asking for scope updates or starting implementation.
5. After creating the worktree, confirm with the owner if the implementation plan needs updates before proceeding.

### Step 3: Worktree Creation
1. Create a worktree and branch with `git worktree add .worktrees/<task-name> -b codex/<task-name>`.
2. Start a new Codex thread with cwd set to `.worktrees/<task-name>`.
3. Keep the session scoped to that task and branch only.

### Step 4: Implementation
1. Implement only within the worktree for the claimed WI.
2. Keep changes scoped to the WI’s files and Definition of Done.
3. Coordinate interface changes with the owner before proceeding.

### Step 5: Verification (Definition of Done)
1. Code compiles/runs end-to-end.
2. Tests are added or updated, and all tests pass.
3. Lint passes with no errors.
4. Code is formatted (Ruff format).
5. `README.md` is updated if usage, setup, or commands changed.
6. `docs/decisions.md` is updated if any non-trivial decisions were made.

### Step 6: Merge and Status Update
1. Commit changes inside the worktree branch.
2. In the primary worktree, run `git checkout main`.
3. Merge with `git merge codex/<task-name>`.
4. Resolve any merge conflicts in the primary worktree.
5. Only after a successful merge and conflict resolution, move the WI to Done in `docs/prd/STATUS.md` and add a short handoff note if needed.

### Step 7: Cleanup
1. `git worktree remove .worktrees/<task-name>`
2. `git branch -d codex/<task-name>`

### Worktree Rules
- Branch names must use the `codex/` prefix.
- Use `codex/wi-<id>-<short>` naming, e.g. `codex/wi-03-gesture`.
- Each Codex thread must use exactly one worktree and one branch.
- Resolve merge conflicts in the primary worktree only.

### One-Time Setup
- Run `mkdir -p .worktrees`.
- Ensure `.worktrees/` is ignored by Git (see `.gitignore`).

### Task Ownership and Handoff
- The session that claims a WI owns it until merge.
- If handing off, add a brief note in `docs/prd/STATUS.md` (what changed, what’s left, risks).

### Scope Control
- If a change expands scope beyond the current WI or implementation plan, update the plan first.
- Do not implement out-of-scope changes without owner approval.

### Decision Log (Local Only)
- Record notable decisions in `docs/decisions.md` with date, decision, and rationale.

### Local Status Board (Not Versioned)
- `docs/prd/STATUS.md` is a local-only kanban board and must remain ignored by Git.
- The implementation plan is the detailed source of truth; the status board stores only WI IDs and short titles.
- Each WI must list dependencies; move blocked items to the Blocked section.

### Implementation Plan (Local Only)
- Use `docs/impl-<identifier>.md` for the detailed implementation plan.
- The plan defines WI IDs and full task details. `docs/prd/STATUS.md` only references those WI IDs.
- Implementation plans are local-only and must remain ignored by Git.

### Documentation Visibility (Local vs Shared)
- This repository is currently local-only for PRDs and implementation plans.
- Local-only means `docs/prd/` and `docs/impl-*.md` are ignored by Git.
- If we ever switch to shared documentation, remove the ignores and place PRDs/impl plans in a versioned location.

### AGENTS Updates
- `AGENTS.md` is the source of truth for how we work in this repo.
- Update `AGENTS.md` immediately when any workflow, tooling command, or convention changes.
- If workflow changes are discovered mid-task, update `AGENTS.md` in a small, dedicated branch (e.g., `codex/agents`) and merge it first.
- Do not bundle `AGENTS.md` updates with feature work unless explicitly requested.

## Project Structure & Module Organization
- `yolocam/` contains the Python package. The current entry point is `yolocam.__init__.py` with `main()`.
- `pyproject.toml` defines packaging metadata and the console script `yolocam`.
- `README.md` is the project overview; update it when usage or setup changes.
- No dedicated `tests/` or `assets/` directories exist yet.

## Build, Test, and Development Commands
- Use `uv` for installs and tooling.
- `uv sync` installs dependencies once they are added.
- `uv run yolocam` runs the console script locally.
- `uv run pytest` runs tests (use with coverage once `pytest-cov` is added).
- `uv run ruff check --fix` applies linting fixes.
- `uv run ruff format` formats code.
- Do not use `pip`, `uv pip`, or activate a virtualenv; run everything through `uv`.
- Manage dependencies with `uv add <package>`, `uv add --dev <package>`, and remove with `uv remove <package>`.

## Coding Style & Formatting
- Format with Ruff format (Black-compatible), 100-character line length, 4-space indentation.
- Lint with Ruff using the same line length; import ordering follows Ruff’s isort rules.
- Use `snake_case` for functions/variables, `PascalCase` for classes, and lowercase module filenames.
- Prefer explicit type hints for public functions.

## Testing Guidelines
- Framework: pytest with pytest-cov.
- Place tests in `tests/` and name files `test_*.py`.
- Keep fixtures/data lightweight; prefer temp dirs or small samples when needed.

## Commit & Pull Request Guidelines
- Commit messages follow Conventional Commit style with scope and emoji, e.g. `feat(core): :sparkles: add webcam loop`.
- Prefer small, incremental commits per WI as milestones are completed (code + tests + docs).
- PRs should include a short summary, test results (`uv run pytest`), and note any config/env changes.
- Include screenshots or short clips for UI/visual changes (e.g., webcam overlays).

## Configuration & Environment Notes
- Python requirement is `>=3.14` per `pyproject.toml`.
- Keep `pyproject.toml` as the source of truth for entry points and packaging metadata.
