# AGENTS.md

Rules for AI agents and contributors working in this repository. Read this file before making any git or documentation changes.

## Branch policy (IMPORTANT)

- `main` is the stable branch. **Never commit, push, force-push, merge, rebase, or reset `main`.**
- Active development branch: `feature/new-change`. All work stays here until the user explicitly says it is ready to merge.
- **Do not open a pull request** into `main` unless the user explicitly asks for it.
- Before any git write operation, verify the current branch:

  ```bash
  git branch --show-current
  ```

  Expected output: `feature/new-change`.

- If the current branch is `main`, switch before editing or committing:

  ```bash
  git switch feature/new-change
  ```

- If the branch is missing locally, restore it from the remote:

  ```bash
  git fetch origin
  git switch --track origin/feature/new-change
  ```

- Push only to this branch:

  ```bash
  git push origin feature/new-change
  ```

- Never run `git push --all`, `git push origin main`, or `git push --force` without explicit user confirmation.

## Remote branches

- Only two branches should exist: `main` and `feature/new-change`.
- `optimize-workflow` was deleted because it was fully merged into `main`. Do not recreate it.

## Git identity

This repo already has a local identity configured:

```text
fhfjjfjd <207658924+fhfjjfjd@users.noreply.github.com>
```

Do not override it with global config.

## Documentation rules

- `README.md` must stay in **English**.
- Keep `README.md` in sync with `.github/workflows/main.yml` and `.github/workflows/rdp-lite.yml`, especially:
  - available inputs,
  - `timeout-minutes`,
  - preinstalled packages,
  - repository structure.
- Do not re-add these removed files:
  - `H.sh`
  - `Huy.sh`
  - `.github/workflows/.pdca-status.json`
  - `.github/workflows/snake_game_instructions.md`
  - `.github/workflows/win11.yml`
  - `.github/workflows/ubuntu.yml`

## Standard workflow

1. Read this file.
2. Confirm the current branch is `feature/new-change`.
3. Make the change.
4. Commit using a Conventional Commit message.
5. Push to `feature/new-change`.
6. Report the commit hash. Do not create a PR unless asked.

## Merge rule

Merge `feature/new-change` into `main` **only** after the user explicitly says the work is ready. Confirm again before merging.
