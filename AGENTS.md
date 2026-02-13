# AGENTS.md

## Repo purpose
This service provides recommendations for other products based on the currently selected product.

## Tech stack
- Python
- Docker

## Build / test / lint / run (best-effort)

### Bootstrap
- `python -m venv .venv && . .venv/bin/activate`
- `pip install -r requirements.txt  # if present`

### Build
- (not detected; check README/Makefile/package scripts)

### Test
- `pytest  # if present`

### Lint / format
- `ruff check .  # if present`

### Run
- (not detected; check README/Makefile/package scripts)

## Project layout (where to look)
- Start with `README.md` and `.github/workflows/`.
- Common conventions (if present): `src/`, `lib/`, `cmd/`, `internal/`, `packages/`.
- Look for build entrypoints: `Makefile`, `package.json`, `go.mod`, `pyproject.toml`.

## CI / workflows
- (none detected)

## Common gotchas
- Some commands above are **best-effort guesses** based on repository signals; prefer README/Makefile/package scripts when they disagree.
- If CI fails, check workflow logs for exact tool versions and required secrets.
