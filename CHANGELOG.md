# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [0.2.0] — 2026-12-06

**A status can change for the same calls:** a channel that has never succeeded now
reports `DISCONNECTED` after a failure, where 0.1.0 reported `DEGRADED`. Under the
README's Compatibility rules that is a behaviour change, which is why this is a
minor release.

### Changed

- **#3: a channel that has never succeeded stays `DISCONNECTED`.**
  `HealthMonitor.record_failure` left the status unchanged below the degraded
  threshold, and for a channel with no history it fell back to `DEGRADED`. So one
  failure moved an unknown channel from `DISCONNECTED`, which `snapshot()` reports
  for it, to `DEGRADED` ("recent failures, still operating"), though it had never
  operated, while a connected channel stayed `CONNECTED` until its third failure.
  Now a channel with no success on record is `DISCONNECTED` however often it
  fails; `failure_count` and `last_error` still update. After its first success it
  follows the thresholds as before. `is_healthy` is unchanged (`False` for both).
  nodus-adapter-base and nodus-delivery read no status values; both suites pass.

### Added

- **`py.typed`.** The package already had type hints, but without this marker mypy
  and other type checkers ignored them in an installed copy. nodus-adapter-base
  0.2.1 ships `py.typed` too, so type checkers now follow its signatures into this
  package's types.
- **PyPI metadata.** Adds classifiers (Python 3.11–3.13, `Typing :: Typed`), keywords,
  and Changelog and Issues links. `license` is now the SPDX expression `"MIT"` rather
  than the deprecated `{ text = ... }` table.
- **README: "Compatibility".** Lists which changes to the types, the `ChannelAdapter`
  protocol and `HealthMonitor` break the packages built on them.

---

## [0.1.0] — 2026-05-30

Initial release.

### Added

- **`Peer`** — messaging identity within a channel. Fields: `id`,
  `channel_id`, optional `display_name`, `raw`.

- **`Attachment`** — file or media attached to a message. Fields: `type`,
  optional `mime_type`, `url`, `content`, `filename`, `size_bytes`.

- **`Message`** — normalized inbound message from any channel. Fields: `id`,
  `channel_id`, `sender`, `content`, `timestamp`, `attachments`,
  `reply_to_id`, `thread_id`, `raw`.

- **`ChannelInfo`** — static capabilities and limits for a channel. Fields:
  `id`, `display_name`, `supports_threads`, `supports_markdown`,
  `max_message_length`, `supports_attachments`.

- **`ChannelAdapter`** — `@runtime_checkable` Protocol. Properties:
  `channel_id` (str) and `info` (ChannelInfo). Methods: `connect()`,
  `disconnect()`, `send()`, `subscribe()`, `health_check()`. All seven are
  required for `isinstance(x, ChannelAdapter)`.

- **`ChannelRegistry`** — thread-safe adapter registry. `register`,
  `unregister`, `get`, `list`, `in`, `len`.

- **`ChannelHealth`** — status constants: `CONNECTED`, `DEGRADED`,
  `DISCONNECTED`.

- **`HealthSnapshot`** — point-in-time health for one channel. Fields:
  `channel_id`, `status`, `last_success`, `failure_count`, `last_error`;
  `is_healthy` property.

- **`HealthMonitor`** — records success/failure events and derives health
  status (DEGRADED at 3 consecutive failures, DISCONNECTED at 10).
  `record_success(channel_id)`, `record_failure(channel_id, error)`,
  `snapshot(channel_id)`, `all_snapshots()`, `is_healthy(channel_id)`.

*(This entry was corrected on 2026-12-05 against the 0.1.0 code, which the
current modules still match. It had listed fields and methods that never
existed — `media_type`, `peer`, `text`, `received_at`, `metadata`,
`supports_reactions`, `list_all`, `success_count`, `last_failure_at`, a
`reason` argument — and called `connect`, `disconnect` and `health_check`
optional.)*

- **24 tests** across three test files (health, registry, types).

- **No required dependencies** — pure stdlib.

[0.2.0]: https://github.com/Masterplanner25/nodus-channels/releases/tag/v0.2.0
[0.1.0]: https://pypi.org/project/nodus-channels/0.1.0/
