# Bitrix Pace

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md)

Bitrix Pace is a sender-side QUIC congestion controller for Rust applications using **Quinn 0.11**. It estimates how much data the path can carry from delivery rate and round-trip time (RTT).

On a simulated 100 Mbps link with a 40 ms base RTT and 0.1% random packet loss, Pace delivered **241.0 MB in 20 seconds**. Quinn’s CUBIC delivered **37.6 MB**. The trade-off was 10.4 ms more RTT under load with Pace.

![6.4× as much data in 20 seconds](docs/figures/en/01-delivery.svg)

## Enable Pace

Run these commands in a Quinn 0.11 project. Use a Rust toolchain that supports the 2024 edition.

~~~sh
git clone https://github.com/0xDEADCA7/Bitrix-Pace.git ../bitrix-pace
cargo add --path ../bitrix-pace
~~~

Configure the endpoint that sends the bulk data before opening a connection. For downloads, this is usually the server.

~~~rust
use std::sync::Arc;
use bitrix_pace::Pace;
use quinn::{ServerConfig, TransportConfig};

fn enable_pace(server: &mut ServerConfig, mut transport: TransportConfig) {
    transport.congestion_controller_factory(Arc::new(Pace));
    server.transport_config(Arc::new(transport));
}
~~~

Pass the resulting configuration to Quinn. For custom transport settings and bidirectional applications, see the [integration guide](GUIDE.md).

## Why the window matters

The congestion window limits how much data can be in flight before acknowledgements arrive. At 100 Mbps and 40 ms RTT, filling the path takes about **500 kB**. A smaller window can leave the sender waiting even when bandwidth is available.

![How Pace sustains throughput under packet loss](docs/figures/en/02-window.svg)

After startup, Pace reduces its boost in response to loss when both thresholds are exceeded in one round: **2% of bytes** and **four MTUs**. It also tracks rising RTT. The brief dip near 10 seconds occurs when Pace drains the queue to refresh its baseline.

## Where the difference appears

With no injected random loss at 40 ms RTT, both controllers reached about 96 Mbps. As random loss increased, CUBIC’s throughput fell sharply in this model.

![How packet loss affects throughput](docs/figures/en/03-loss.svg)

At 0.1% loss, shortening the base RTT to 5 ms narrowed the gap. Pace reached 97.6 Mbps and CUBIC 78.4 Mbps.

![Throughput and latency](docs/figures/en/04-latency.svg)

## Choosing a controller

**Test Pace** for large files, backups and replication over paths with sporadic loss and long round trips. **Compare CUBIC** if responsiveness under load matters more. At 40 ms base RTT and 0.1% loss, the median RTT under load was 40.2 ms with CUBIC and 50.6 ms with Pace.

![When to use Pace or CUBIC](docs/figures/en/05-choice.svg)

## Measurement notes

The in-memory simulation used quinn-proto 0.11.19, one continuous stream, a 100 Mbps forward link, a 60 ms queue threshold and no added jitter. Random loss applied in both directions. Queue drops were possible even at 0% random loss.

Figures 3 and 4 use [160 runs](docs/runs.csv). Figures 1, 2 and 5 use [40 additional runs sampled every 100 ms](docs/trace.csv). Each configuration has 20 runs of 20 seconds per controller. Values are medians. RTT uses the sender’s smoothed estimate. Test your own routes with competing traffic and short requests before deploying.

---

[Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [GPLv3](LICENSE)
