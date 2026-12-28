<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/pace-dark.svg">
    <img alt="Bitrix Pace" src="docs/pace.svg" width="310">
  </picture>
</h1>

<p align="center"><strong>QUIC congestion control for bulk transfers in Rust</strong></p>

<p align="center"><a href="GUIDE.md">Integration guide</a> &nbsp; · &nbsp; <a href="docs/BENCHMARKS.md">Benchmarks</a> &nbsp; · &nbsp; <a href="ARCHITECTURE.md">Architecture</a> &nbsp; · &nbsp; <a href="CONTRIBUTING.md">Contributing</a></p>

<p align="center"><strong>English</strong> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a></p>

Pace is a drop-in congestion controller for **Quinn 0.11**. It estimates how much data to keep in flight from delivery rate and round-trip time (RTT). This helps sustain throughput on long transfers with occasional packet loss.

**Only the sender needs Pace.** The peer can keep its own controller. The QUIC wire format stays the same.

## Quick start

In a Quinn 0.11 project with a Rust 2024 toolchain, add [v0.1.0](https://github.com/0xDEADCA7/Bitrix-Pace/tree/v0.1.0) directly from GitHub.

~~~sh
cargo add --git https://github.com/0xDEADCA7/Bitrix-Pace --tag v0.1.0
~~~

For a file download, configure the server before opening connections. Pass in your existing transport settings to preserve stream limits, timeouts and keepalives.

~~~rust
use bitrix_pace::Pace;
use quinn::{ServerConfig, TransportConfig};
use std::sync::Arc;

pub fn enable_pace(server: &mut ServerConfig, mut transport: TransportConfig) {
    transport.congestion_controller_factory(Arc::new(Pace));
    server.transport_config(Arc::new(transport));
}
~~~

For uploads, apply the same transport to the client. The [integration guide](GUIDE.md) covers both directions, testing and rollback.

## When to use Pace

Try Pace for backups, replication and large file transfers on paths with sporadic loss. With no random loss, both controllers nearly saturated our simulated **100 Mbps** link. At **0.1% loss** and **40 ms base RTT**, Pace delivered **96.4 Mbps** and CUBIC **15.1 Mbps**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/en/overview-dark.svg">
  <img width="100%" alt="Median throughput at 0%, 0.1% and 1% random loss" src="docs/figures/en/overview.svg">
</picture>

**Latency matters too.** At 0.1% loss the median RTT under load was 50.6 ms with Pace and 40.2 ms with CUBIC. These figures come from a single-stream simulation. Measure latency and competing traffic on your own network before switching.

[Benchmark report, methodology and raw data →](docs/BENCHMARKS.md)

## How it works

Pace starts with a window of 32 MTUs. After startup, it filters out isolated rate spikes and probes for spare capacity. About every ten seconds during active transmission it briefly reduces the window to measure the path delay with less queueing. Each connection keeps its own state.

[Window calculation and state transitions →](ARCHITECTURE.md)

## Development

~~~sh
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
~~~

[Contributing](CONTRIBUTING.md) · [GPLv3](LICENSE)
