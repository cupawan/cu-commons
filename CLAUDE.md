# CLAUDE.md

cu-commons is a small, **public** Python library (3.12+) of API clients and helpers. The owner's other projects install it from a pinned git tag. Code is in `src/cu_commons/`, tests in `tests/`.

## Commands

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[all,dev]"   # setup
ruff check .                  # lint
pytest -q                     # tests
python -m build               # build
```

CI runs lint, tests and build on Python 3.12 and 3.13.

## Rules

- **Public repo:** no secrets, personal data or real names anywhere, including examples, tests and commit messages. Use placeholders such as `owner/repo`. The only exceptions are the author credit in `LICENSE` and `pyproject.toml`, and the repo's own URL.
- **Keep it light:** the core depends only on `requests`. Heavier dependencies are optional extras in `pyproject.toml`, imported inside the function that needs them, never at module top level.
- **Explicit credentials:** clients take credentials as arguments; `from_env()` is an optional shortcut. Nothing reads secrets silently. `lambda_handler` is the one wrapper that reads the environment itself (`SSM_PREFIX`, alert bot settings); this is documented, so don't add others.
- **Tests:** code changes come with tests. Run lint and tests after editing, and tell me if anything fails.
- **Large changes:** propose a plan and wait for my approval.

## Git

- Show me the diff before committing.
- Never push, force-push, tag, delete branches or touch secrets without my explicit OK. An OK to commit is not an OK to push.
- After a push, remind me to press **Sync now** in my Code project.

## Releases

1. Tell me before making a breaking change.
2. Update the version in `pyproject.toml`, `CHANGELOG.md` and the install line in `README.md`.
3. Commit, then tag `vX.Y.Z` (with my OK, as above).

Never move or delete a published tag: other projects pin to it.

## FYI

Design and decisions happen in my Code project, which only reads this repo and sends changes as change notes.
