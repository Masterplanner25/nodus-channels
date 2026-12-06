# nodus-channels — Claude instructions

## What this is, and where it sits

The core vocabulary for multi-channel messaging: the types `Message`, `Peer`,
`Attachment` and `ChannelInfo`; the `ChannelAdapter` protocol (`@runtime_checkable`);
a thread-safe `ChannelRegistry`; and `HealthMonitor`, which derives
CONNECTED → DEGRADED (3 failures) → DISCONNECTED (10) per channel. Concrete adapters live
elsewhere. Pure stdlib. Published to **PyPI** as `nodus-channels`.

It does **not** depend on `nodus-lang` and is **not** a registered dependent (absent
from `tools/nodus_lang_dependents.json` in `C:\dev\Coding Language`). It sits at the
bottom of a chain of first-party packages that import its names, so a rename here breaks
them, not this suite:

- `nodus-adapter-base` (`C:\dev\nodus-adapters\base`) declares `nodus-channels>=0.1.0`
  and imports `Attachment`, `ChannelInfo`, `ChannelRegistry`, `Message` and
  `nodus_channels.health.HealthMonitor`.
- `nodus-delivery` (`C:\dev\nodus-delivery`) declares it; `nodus_delivery/router.py`
  imports `ChannelRegistry` and `Message` under `TYPE_CHECKING` and duck-types them at
  run time.
- `claw` (`C:\dev\claw`) declares it; its six adapters (`claw_discord`, `claw_slack`, ...)
  import `ChannelInfo`, `Message`, `Peer` and (five of them) `Attachment`, and subclass
  `nodus_adapter_base.BaseChannelAdapter`.

## Running and testing

```powershell
cd C:\dev\nodus-channels
& "C:/dev/Coding Language/.venv/Scripts/python.exe" -m pytest -q
```

The language repo's `.venv` has this package installed editable, with `pytest-asyncio`
(`asyncio_mode = "auto"`). Ruff is not configured here and `ruff check .` reports two
E701 lines in `tests/test_registry.py`.

**CI** (`.github/workflows/ci.yml`, since 2026-12-06) has two jobs:
- **`test`**, the required status check on `main` (branches up to date, applied to
  admins). It runs pytest on Python 3.11, 3.12 and 3.13, the versions the classifiers
  list, so a new classifier needs a matching version in the job. It builds the wheel and
  sdist and runs `twine check`. Then, from `/tmp`, it installs the wheel and checks
  three things: it imports with no dependencies, it ships `py.typed` and `LICENSE`, and
  a minimal adapter passes `isinstance(..., ChannelAdapter)`. If the job is renamed, the
  protection rule has to change with it.
- **`dependents`**, not required. It installs this checkout, then clones the `main` of
  nodus-adapters and nodus-delivery and runs their suites against it. A failure there
  usually means a breaking change here; it can also mean their `main` is broken.

After changing a type's fields or the protocol, run the dependents' suites locally too:
`C:\dev\nodus-adapters\base` (from `base/`: run from the repo root, its 5 async tests
fail because the pytest config lives in `base/pyproject.toml`) and
`C:\dev\nodus-delivery`. The README's "Compatibility" section says which changes break
them.

## Rules

- **Every protocol member is required by `isinstance`.** `ChannelAdapter` declares
  `channel_id` and `info` (properties) and `connect`, `disconnect`, `send`, `subscribe`,
  `health_check`. A runtime-checkable protocol checks all of them: a class without
  `connect()`, `disconnect()` or `health_check()` fails `isinstance(x, ChannelAdapter)`
  (the 0.1.0 CHANGELOG called them optional until 2026-12-05). Adding a member to the protocol makes every
  existing adapter stop passing that check.
- **Code against `nodus_channels/`, and run an example before documenting it.** Until
  2026-12-05 the README and the 0.1.0 CHANGELOG described `Attachment.media_type`,
  `Message.peer` / `.text`, `registry.list_all()` and `record_failure(reason=)`, none of
  which ever existed.

## Version: one place

`pyproject.toml` (`version =`). There is no `__version__` in the package. The README's
**Status** line and `llms.txt` repeat it in prose.

## Release

Published on PyPI (0.1.0, 0.2.0). There is **no git tag and no GitHub release** for
0.1.0; `CHANGELOG.md` links 0.1.0 to its PyPI page. `v0.2.0` has both.

1. `CHANGELOG.md` `[Unreleased]` → `[X.Y.Z] — date`; bump `pyproject.toml`, the README
   Status line and `llms.txt`.
2. Run the suite, and the dependents' suites if a public name changed. PR to `main` and
   merge it (`main` requires a PR).
3. Clear `dist/` (it holds the 0.1.0 build), then `python -m build` from a clean tree and
   `python -m twine check dist/*`.
4. `python -m twine upload dist/*` (account-scoped token in `~/.pypirc`).
   **Never write a token into any file in any repo.**
5. Tag `vX.Y.Z` and create the GitHub release **only after** the upload succeeds.
6. `pip install nodus-channels==X.Y.Z` in a fresh venv to confirm. PyPI's JSON API and
   simple index lag for minutes after an upload; that is not a failed upload.

## Repo mechanics

- **Default branch is `main`.** Branch, PR, the user merges. Commit with the
  `Co-Authored-By: Claude <model you are running> <noreply@anthropic.com>` trailer.
- A commit or PR body with `fix`/`close`/`resolve` before `#N` closes issue N on merge,
  even after "not". Only use them for issues the change resolves.
- `CHANGELOG.md` entries go in `[Unreleased]` in the same PR as the change.
- `Session Handoff Summary.md` at the root is gitignored: local notes on where work
  stopped, replaced each session, never committed.
- Write files containing backslashes with the editor tools, not shell heredocs.
