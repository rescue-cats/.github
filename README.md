# rescue-cats

Minimalist, single-binary Linux security tools written in Rust. Built to replace aging, bloated daemons with fast, auditable primitives.

## Principles

* **Zero telemetry.** No phone-home, no analytics, no mandatory cloud accounts.
* **Single static binaries.** Minimal runtime dependencies, low memory footprint, and `systemd`-native operation.
* **Modern Linux primitives.** Target current kernel interfaces (`nftables`, `fanotify`, namespaces) instead of carrying decades of legacy compatibility.
* **Small, auditable surface.** Strict defaults, minimal dependency trees, and predictable failure modes.

## Projects

| Tool | Replaces | Status | Description |
| :--- | :--- | :--- | :--- |
| **[`spritz`](https://github.com/rescue-cats/spritz)** | Fail2Ban | In development | Fast, `nftables`-native intrusion prevention daemon with structured log ingestion and atomic set updates. |

## Releases & Security

* All releases ship with SHA-256 checksums and signed Git tags.
* To report a vulnerability, see our [`SECURITY.md`](SECURITY.md).
