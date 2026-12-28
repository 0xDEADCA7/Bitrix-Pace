<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/pace-dark.svg">
    <img alt="Bitrix Pace" src="docs/pace.svg" width="310">
  </picture>
</h1>

<p align="center"><strong>QUIC-Überlaststeuerung für große Datenübertragungen in Rust</strong></p>

<p align="center"><a href="GUIDE.md">Integration</a> &nbsp; · &nbsp; <a href="docs/BENCHMARKS.de.md">Benchmarks</a> &nbsp; · &nbsp; <a href="ARCHITECTURE.md">Architektur</a> &nbsp; · &nbsp; <a href="CONTRIBUTING.md">Mitwirken</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Deutsch</strong></p>

Pace ersetzt die standardmäßige Überlaststeuerung in **Quinn 0.11**. Aus der Zustellrate und der Paketumlaufzeit (RTT) berechnet Pace, wie viele Bytes gleichzeitig unterwegs sein dürfen. So können lange Übertragungen die verfügbare Bandbreite auch bei vereinzelten Paketverlusten nutzen.

**Nur der Sender benötigt Pace.** Die Gegenstelle kann ihr bisheriges Verfahren beibehalten. Das QUIC-Paketformat bleibt unverändert.

## Schnellstart

Fügen Sie in einem Projekt mit Quinn 0.11 und einer Toolchain für Rust 2024 die [Version 0.1.0](https://github.com/0xDEADCA7/Bitrix-Pace/tree/v0.1.0) direkt von GitHub hinzu.

~~~sh
cargo add --git https://github.com/0xDEADCA7/Bitrix-Pace --tag v0.1.0
~~~

Bei einem Download sendet der Server die Daten. Rufen Sie die Funktion vor dem Verbindungsaufbau mit Ihrer bisherigen Transportkonfiguration auf. So bleiben Stream-Limits, Zeitlimits und Keepalive-Einstellungen erhalten.

~~~rust
use bitrix_pace::Pace;
use quinn::{ServerConfig, TransportConfig};
use std::sync::Arc;

pub fn enable_pace(server: &mut ServerConfig, mut transport: TransportConfig) {
    transport.congestion_controller_factory(Arc::new(Pace));
    server.transport_config(Arc::new(transport));
}
~~~

Bei Uploads konfigurieren Sie den Client. Die [Anleitung](GUIDE.md) erklärt beide Richtungen, den Test und die Rückkehr zur vorherigen Konfiguration.

## Wann sich Pace lohnt

Pace eignet sich für einen Test mit Backups, Replikation und großen Dateien bei sporadischem Paketverlust. Ohne zufällige Verluste lasteten beide Verfahren die simulierte **100-Mbit/s-Verbindung** fast vollständig aus. Bei **0,1 % Verlust** und **40 ms Basis-RTT** erreichte Pace **96,4 Mbit/s**, CUBIC **15,1 Mbit/s**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/de/overview-dark.svg">
  <img width="100%" alt="Medianer Durchsatz bei 0 %, 0,1 % und 1 % Paketverlust" src="docs/figures/de/overview.svg">
</picture>

**Beachten Sie die Latenz.** Bei 0,1 % Verlust lag die mediane RTT unter Last mit Pace bei 50,6 ms und mit CUBIC bei 40,2 ms. Die Simulation verwendete einen einzigen Datenstrom. Prüfen Sie vor der Umstellung die Latenz und die Auswirkungen auf parallele Übertragungen in Ihrem Netz.

[Messbericht, Methodik und Rohdaten →](docs/BENCHMARKS.de.md)

## Funktionsweise

Pace startet mit einem Fenster von 32 MTU. Nach der Anlaufphase filtert der Regler einzelne Ratenspitzen heraus und prüft, ob noch Bandbreite verfügbar ist. Etwa alle zehn Sekunden verkleinert er bei aktiver Übertragung kurz das Fenster, um die Laufzeit bei kürzerer Warteschlange zu messen. Jede Verbindung hat ihren eigenen Zustand.

[Fensterberechnung und Zustandsübergänge →](ARCHITECTURE.md)

## Entwicklung

~~~sh
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
~~~

[Mitwirken](CONTRIBUTING.md) · [GPLv3](LICENSE)
