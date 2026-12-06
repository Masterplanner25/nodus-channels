# Contributing to nodus-channels

## Setup

```bash
git clone https://github.com/Masterplanner25/nodus-channels.git
cd nodus-channels
pip install -e ".[dev]"
```

## Running tests

```bash
pytest tests/ -q
```

## Code style

- Python 3.11+
- No required external dependencies (stdlib only)
- Type hints on all public functions
- `ChannelAdapter` is a protocol — new adapters satisfy it by structure,
  not inheritance

## Changing a type or the protocol

nodus-adapter-base, nodus-delivery and claw import these names, so a change
here can break them while this suite stays green. Before changing a field, the
`ChannelAdapter` protocol or `HealthMonitor`'s behaviour, read
[Compatibility](README.md#compatibility) in the README. In the PR, say what
existing code has to change. CI's `dependents` job runs nodus-adapter-base's and
nodus-delivery's suites against your branch. It is not required for merging,
but a failure there usually means a breaking change.

## Submitting changes

`main` is protected. Every change goes through a pull request, including the
maintainer's.

1. Fork the repo, or create a branch from `main`.
2. Add tests for any new behaviour.
3. Add an entry under `## [Unreleased]` in `CHANGELOG.md`, in the same PR.
4. Open a pull request saying what changes and why.
5. CI (`.github/workflows/ci.yml`) runs two jobs:
   - **`test`**:
     - pytest on Python 3.11, 3.12 and 3.13;
     - builds the wheel and sdist and checks them with `twine check`;
     - installs the wheel in a clean venv and checks a minimal adapter against
       `ChannelAdapter`.
   - **`dependents`**: the test suites of the packages built on this one.

   The PR can merge only when `test` passes and the branch is up to date with
   `main`. Use "Update branch" on the PR if it falls behind.
