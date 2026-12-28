<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/pace-dark.svg">
    <img alt="Bitrix Pace" src="docs/pace.svg" width="310">
  </picture>
</h1>

<p align="center"><strong>Контроллер перегрузки QUIC для передачи больших файлов на Rust</strong></p>

<p align="center"><a href="GUIDE.md">Интеграция</a> &nbsp; · &nbsp; <a href="docs/BENCHMARKS.ru.md">Замеры</a> &nbsp; · &nbsp; <a href="ARCHITECTURE.md">Архитектура</a> &nbsp; · &nbsp; <a href="CONTRIBUTING.md">Участие в разработке</a></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <strong>Русский</strong> &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a></p>

Pace заменяет стандартный контроллер перегрузки в **Quinn 0.11**. По скорости доставки и времени до подтверждения (RTT) он определяет, сколько данных отправитель может держать в пути. Это помогает поддерживать скорость при редких потерях пакетов во время длинных передач.

**Pace нужен только отправителю.** Получатель может оставить свой контроллер. Формат пакетов QUIC не меняется.

## Быстрый старт

В проекте с Quinn 0.11 и поддержкой Rust 2024 подключите [версию 0.1.0](https://github.com/0xDEADCA7/Bitrix-Pace/tree/v0.1.0) с GitHub.

~~~sh
cargo add --git https://github.com/0xDEADCA7/Bitrix-Pace --tag v0.1.0
~~~

При скачивании файла отправитель — сервер. Вызовите эту функцию до открытия соединений и передайте текущие настройки транспорта, чтобы сохранить лимиты потоков, тайм-ауты и keepalive.

~~~rust
use bitrix_pace::Pace;
use quinn::{ServerConfig, TransportConfig};
use std::sync::Arc;

pub fn enable_pace(server: &mut ServerConfig, mut transport: TransportConfig) {
    transport.congestion_controller_factory(Arc::new(Pace));
    server.transport_config(Arc::new(transport));
}
~~~

Для отправки файла с клиента настройте транспорт на клиенте. В [руководстве](GUIDE.md) показаны оба направления, проверка и возврат к исходным настройкам.

## Когда выбирать Pace

Pace стоит проверить на резервных копиях, репликации и больших файлах, если в сети иногда теряются пакеты. Без случайных потерь оба контроллера почти полностью загрузили модель канала **100 Мбит/с**. При **0,1 % потерь** и **базовом RTT 40 мс** скорость Pace составила **96,4 Мбит/с**, а CUBIC — **15,1 Мбит/с**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/ru/overview-dark.svg">
  <img width="100%" alt="Медианная скорость при случайных потерях 0 %, 0,1 % и 1 %" src="docs/figures/ru/overview.svg">
</picture>

**Учитывайте задержку.** При потерях 0,1 % медианный RTT под нагрузкой составил 50,6 мс у Pace и 40,2 мс у CUBIC. В симуляции работал один поток. Перед переходом проверьте задержку и влияние на другие потоки в своей сети.

[Все графики, методика и исходные данные →](docs/BENCHMARKS.ru.md)

## Как это работает

Начальное окно Pace составляет 32 MTU. После разгона контроллер отфильтровывает отдельные всплески скорости и проверяет, есть ли запас пропускной способности. Примерно раз в десять секунд активной передачи Pace ненадолго уменьшает окно, чтобы оценить задержку без накопившейся очереди. У каждого соединения своё состояние.

[Расчёт окна и режимы работы →](ARCHITECTURE.md)

## Разработка

~~~sh
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
~~~

[Как внести изменения](CONTRIBUTING.md) · [GPLv3](LICENSE)
