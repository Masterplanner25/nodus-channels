# nodus-channels

**Multi-channel messaging protocol and core types for Nodus AI systems.**

Defines the standard vocabulary for multi-channel AI assistants: normalized
message types, a channel adapter protocol, a thread-safe registry, and
per-channel health monitoring. Concrete adapters (Slack, Discord, Telegram,
webhook, etc.) are separate packages that implement the `ChannelAdapter`
protocol.

No required external dependencies — pure stdlib.

> **Status:** v0.1.0 — published on [PyPI](https://pypi.org/project/nodus-channels/).

---

## Install

```bash
pip install nodus-channels
```

---

## What it provides

| Component | Purpose |
|---|---|
| `Message` / `Peer` / `Attachment` / `ChannelInfo` | Normalized inbound message types |
| `ChannelAdapter` | Protocol all concrete adapters must satisfy |
| `ChannelRegistry` | Thread-safe adapter registry |
| `HealthMonitor` / `HealthSnapshot` / `ChannelHealth` | Per-channel health tracking |

---

## Core types

```python
from datetime import datetime, timezone
from nodus_channels import Message, Peer, Attachment, ChannelInfo

peer = Peer(id="U123", channel_id="slack", display_name="Alice")

msg = Message(
    id="msg-001",
    channel_id="slack",
    sender=peer,
    content="Hello, agent!",
    timestamp=datetime.now(timezone.utc),
    attachments=[Attachment(type="image", mime_type="image/png", url="https://...")],
)

info = ChannelInfo(
    id="slack",
    display_name="Slack",
    max_message_length=4000,
    supports_threads=True,
    supports_attachments=True,
)
```

| Type | Fields (defaults) |
|---|---|
| `Peer` | `id`, `channel_id`, `display_name=None`, `raw={}` |
| `Attachment` | `type` (`"image"`, `"video"`, `"audio"`, `"file"`, `"sticker"`), `mime_type=None`, `url=None`, `content=None` (bytes), `filename=None`, `size_bytes=None` |
| `Message` | `id`, `channel_id`, `sender` (`Peer`), `content`, `timestamp`, `attachments=[]`, `reply_to_id=None`, `thread_id=None`, `raw={}` |
| `ChannelInfo` | `id`, `display_name`, `supports_threads=False`, `supports_markdown=True`, `max_message_length=4000`, `supports_attachments=True` |

---

## ChannelAdapter protocol

Concrete adapters implement this protocol:

```python
from nodus_channels import Attachment, ChannelAdapter, ChannelInfo, Message
from typing import AsyncIterator

class SlackAdapter:
    @property
    def channel_id(self) -> str: return "slack"

    @property
    def info(self) -> ChannelInfo:
        return ChannelInfo(id="slack", display_name="Slack")

    async def connect(self) -> None: ...
    async def disconnect(self) -> None: ...

    async def send(self, content: str, peer_id: str, *, thread_id: str | None = None,
                   reply_to_id: str | None = None,
                   attachments: list[Attachment] | None = None) -> str:
        # returns the platform's message ID
        ...

    def subscribe(self) -> AsyncIterator[Message]:
        # yields inbound messages
        ...

    async def health_check(self) -> bool:
        return True

assert isinstance(SlackAdapter(), ChannelAdapter)  # runtime_checkable
```

`ChannelAdapter` is a `@runtime_checkable` Protocol — `isinstance` checks work
without inheritance. **All seven members are required**: `isinstance` returns
`False` for a class missing any of `channel_id`, `info`, `connect`, `disconnect`,
`send`, `subscribe` or `health_check`. It checks that the names exist, not their
signatures. For a base class with the lifecycle already written, see
[`nodus-adapter-base`](https://pypi.org/project/nodus-adapter-base/).

---

## ChannelRegistry

```python
from nodus_channels import ChannelRegistry

registry = ChannelRegistry()
registry.register(SlackAdapter())        # keyed by adapter.channel_id; replaces any earlier one

adapter = registry.get("slack")          # ChannelAdapter | None
all_adapters = registry.list()           # list[ChannelAdapter]
"slack" in registry                      # True
registry.unregister("slack")             # True if it was registered
len(registry)                            # 0
```

Thread-safe — safe to register/unregister from multiple threads. `register()`
does not check the adapter against the protocol.

---

## HealthMonitor

```python
from nodus_channels import HealthMonitor, ChannelHealth

monitor = HealthMonitor()
monitor.record_success("slack")
monitor.record_failure("discord", "connection refused")

snap = monitor.snapshot("slack")
print(snap.status, snap.failure_count, snap.last_error)    # connected 0 None

snap2 = monitor.snapshot("discord")
print(snap2.status, snap2.failure_count, snap2.last_error) # disconnected 1 connection refused (never succeeded)
```

A `HealthSnapshot` has `channel_id`, `status`, `last_success`, `failure_count`
(consecutive failures since the last success), `last_error`, and an `is_healthy`
property. `monitor.all_snapshots()` and `monitor.is_healthy(channel_id)` cover
every tracked channel.

Status is driven by the count of consecutive failures:
- `record_success()` sets `CONNECTED` and resets the count to 0.
- `record_failure()`, for a channel that has succeeded before, sets `DEGRADED` at
  3 consecutive failures and `DISCONNECTED` at 10. Below 3 the status is left as
  it was, so a `CONNECTED` channel stays `CONNECTED` for its first two failures.
- A channel that has **never** succeeded stays `DISCONNECTED` however many times
  it fails: `DEGRADED` means "recent failures, still operating", and it has never
  operated. Its `failure_count` and `last_error` still update. Through 0.1.0 such
  a channel became `DEGRADED` on its first failure (#3).
- `snapshot()` of a channel never recorded is `DISCONNECTED`.

---

## Compatibility

Other packages are built on these names: `nodus-adapter-base` (and through it
claw's adapters), `nodus-delivery`, and claw itself. A change here can break
them while this package's own tests stay green, so judge it by what an existing
user of the names sees:

| Change | Effect on existing code | Kind |
|---|---|---|
| New field **with a default, at the end** of a type | None; positional and keyword construction still work | Compatible |
| New field **without a default**, or inserted before existing ones | Every construction that omits it, or passes fields positionally, breaks | Breaking |
| Field removed, renamed or retyped | Code that reads or sets it breaks | Breaking |
| New `ChannelAdapter` member | Every existing adapter stops passing `isinstance(x, ChannelAdapter)` | Breaking |
| A `ChannelAdapter` member's signature changes | `isinstance` still passes (it checks names only), but callers and adapters disagree | Breaking |
| `HealthMonitor` thresholds or transitions change | Adapters and managers reading `status` / `is_healthy` behave differently | Breaking (behaviour) |
| New public name (type, function) | None | Compatible |

Before 1.0, a compatible change takes a patch release and a breaking change a
minor release (0.x → 0.x+1). A breaking change's CHANGELOG entry opens by saying
what breaks. CI runs nodus-adapter-base's and nodus-delivery's test suites
against every change (the `dependents` job), which catches most of these before
they merge.

---

## Design

- **No required dependencies.** Pure stdlib (`threading`, `dataclasses`,
  `datetime`, `typing`).
- **Protocol-based.** `ChannelAdapter` is `@runtime_checkable` — adapters
  satisfy it by structure, not inheritance.
- **Thread-safe.** `ChannelRegistry` uses `threading.Lock`.

---

## Development

```bash
pip install -e ".[dev]"
pytest tests/ -q
```

---

## License

MIT — see [LICENSE](LICENSE).
