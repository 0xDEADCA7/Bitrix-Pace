# Bitrix Pace

[English](README.md) · [Русский](README.ru.md) · **Deutsch**

Bitrix Pace regelt die Überlastung auf der Senderseite von QUIC-Verbindungen in Rust-Anwendungen mit **Quinn 0.11**. Aus der Zustellrate und der Paketumlaufzeit (RTT) schätzt Pace, wie viele Daten gleichzeitig unterwegs sein können.

Auf einer simulierten Verbindung mit 100 Mbit/s, 40 ms Basis-RTT und 0,1 % zufälligem Paketverlust übertrug Pace in 20 Sekunden **241,0 MB**. CUBIC aus Quinn erreichte **37,6 MB**. Dafür lag die RTT unter Last bei Pace um 10,4 ms höher.

![6,4-mal so viele Daten in 20 Sekunden](docs/figures/de/01-delivery.svg)

## Pace einbinden

Führen Sie die Befehle in einem Projekt mit Quinn 0.11 aus. Die Rust-Toolchain muss die Edition 2024 unterstützen.

~~~sh
git clone https://github.com/0xDEADCA7/Bitrix-Pace.git ../bitrix-pace
cargo add --path ../bitrix-pace
~~~

Konfigurieren Sie vor dem Verbindungsaufbau die Seite, die die Nutzdaten sendet. Bei Downloads ist das meist der Server.

~~~rust
use std::sync::Arc;
use bitrix_pace::Pace;
use quinn::{ServerConfig, TransportConfig};

fn enable_pace(server: &mut ServerConfig, mut transport: TransportConfig) {
    transport.congestion_controller_factory(Arc::new(Pace));
    server.transport_config(Arc::new(transport));
}
~~~

Übergeben Sie die Konfiguration an Quinn. Eigene Transporteinstellungen und bidirektionale Übertragungen beschreibt die [Anleitung zur Integration](GUIDE.md).

## Warum die Fenstergröße zählt

Das Überlastfenster begrenzt die Menge gesendeter, noch unbestätigter Daten. Bei 100 Mbit/s und 40 ms RTT müssen etwa **500 kB** unterwegs sein, um die Verbindung auszulasten. Ist das Fenster kleiner, wartet der Sender unter Umständen auf Bestätigungen, obwohl noch Bandbreite frei ist.

![Wie Pace bei Paketverlusten den Durchsatz hält](docs/figures/de/02-window.svg)

Nach dem Anlauf senkt Pace den Verstärkungsfaktor wegen Paketverlusten, wenn in einer Runde **mehr als 2 % der Bytes** und zugleich **mehr als vier MTU** verloren gehen. Pace berücksichtigt auch steigende RTT-Werte. Nach rund zehn Sekunden verkleinert Pace das Fenster kurz, um die Warteschlange abzubauen und die Basis-RTT neu zu messen.

## Wann der Unterschied sichtbar wird

Bei 40 ms RTT ohne künstliche Zufallsverluste erreichten beide Verfahren rund 96 Mbit/s. Mit zunehmenden Verlusten sank der Durchsatz von CUBIC in diesem Modell deutlich.

![Wie Paketverluste den Durchsatz beeinflussen](docs/figures/de/03-loss.svg)

Bei 0,1 % Verlust und einer Basis-RTT von 5 ms fiel der Abstand geringer aus. Pace erreichte 97,6 Mbit/s und CUBIC 78,4 Mbit/s.

![Durchsatz und Latenz](docs/figures/de/04-latency.svg)

## Welches Verfahren passt?

**Testen Sie Pace** für große Dateien, Backups und Replikation auf Strecken mit sporadischen Verlusten und hoher RTT. **Vergleichen Sie CUBIC**, wenn kurze Antwortzeiten unter Last wichtiger sind. Bei 40 ms Basis-RTT und 0,1 % Verlust lag die mediane RTT unter Last mit CUBIC bei 40,2 ms und mit Pace bei 50,6 ms.

![Wann eignet sich Pace, wann CUBIC?](docs/figures/de/05-choice.svg)

## Messverfahren

Die Simulation lief im Speicher mit quinn-proto 0.11.19 und einem kontinuierlichen Datenstrom. Der Hinweg war auf 100 Mbit/s begrenzt, die Warteschlangenschwelle lag bei 60 ms. Es gab keinen zusätzlichen Jitter. Zufallsverluste traten in beiden Richtungen auf. Auch bei 0 % konnten Pakete durch eine volle Warteschlange verloren gehen.

Die Abbildungen 3 und 4 beruhen auf [160 Durchläufen](docs/runs.csv), die Abbildungen 1, 2 und 5 auf [40 weiteren Durchläufen mit Messungen alle 100 ms](docs/trace.csv). Pro Verfahren und Konfiguration gab es 20 Durchläufe zu je 20 Sekunden. Dargestellt sind Mediane. Die RTT beruht auf dem geglätteten Schätzwert des Senders. Testen Sie vor dem Einsatz auch konkurrierende Datenströme und kurze Anfragen auf Ihren eigenen Strecken.

---

[Architektur](ARCHITECTURE.md) · [Mitwirken](CONTRIBUTING.md) · [GPLv3](LICENSE)
