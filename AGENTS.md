# Workspace Rules

## Fork and Branch Workflow

- `upstream` points to `https://github.com/vahapogut/antigravity-add-model.git`.
- `origin` points to `git@github.com:alaireselene/antigravity-add-model.git`.
- Keep `main` clean and synced with `upstream/main`.
- Commit all personal customizations on the `custom` branch.
- Sync upstream updates by fetching `upstream` and rebasing `custom` onto `upstream/main`:
  ```bash
  git fetch upstream && git rebase upstream/main
  ```

## Package Manager and Runtime

- Use `bun` and `bunx` for running scripts, builds, linting, and tests in this workspace.
- Do not use `pnpm` and do not commit `pnpm-lock.yaml` (ignored locally via `.git/info/exclude`).
