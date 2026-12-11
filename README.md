# terminal-polyhedron

Минималистичный 3D-рендерер выпуклых многогранников прямо в терминале. Проект рисует каркас фигуры символами Брайля (2×4 субпикселя на символ), крутит её в реальном времени и поддерживает ручное управление мышью.

![Rust](https://img.shields.io/badge/Rust-2021-orange)
![Terminal](https://img.shields.io/badge/UI-terminal-black)
![License](https://img.shields.io/badge/license-MIT-blue)

## Что умеет

- **Фигуры:** `cube`, `icosahedron`, `dodecahedron`.
- **Рендер:** Braille-растр 2×4, перспективная проекция, z-buffer.
- **Анимация:** авто-вращение с настраиваемой скоростью.
- **Управление:** авто-fit под размер терминала, resize, ручное вращение мышью, zoom колесом.
- **Отладка:** `--dump` печатает один кадр в stdout (без raw mode/TTY) — удобно для CI/скриншотов.

## Быстрый старт

```bash
cargo run
cargo run -- --shape cube
cargo run -- --shape icosahedron --subdivisions 4 --speed 0.4
```

Сборка релиза:

```bash
cargo build --release
./target/release/terminal-polyhedron --shape dodecahedron
```

## Опции CLI

```text
terminal-polyhedron [OPTIONS]
```

| Опция | Описание | По умолчанию |
|---|---|---:|
| `--shape <SHAPE>` | `cube`, `icosahedron`, `dodecahedron` | `dodecahedron` |
| `--fps <FPS>` | Целевой FPS | `120` |
| `--scale <SCALE>` | Масштаб фигуры | `1.0` |
| `--distance <DISTANCE>` | Дистанция камеры по Z | `5.0` |
| `--focal <FOCAL>` | Фокусное расстояние перспективы | `2.0` |
| `--subdivisions <SUBDIVISIONS>` | Сегментов на ребро (больше = плотнее каркас) | `2` |
| `--speed <SPEED>` | Скорость авто-вращения (rad/s) | `0.2` |
| `--dump` | Один кадр в stdout (без TTY/raw mode) | выкл |
| `--cols <COLS>` | Ширина для `--dump` (`$COLUMNS`/80) | авто |
| `--rows <ROWS>` | Высота для `--dump` (`$LINES`/24) | авто |
| `-h`, `--help` | Справка | — |
| `-V`, `--version` | Версия | — |

## Управление

- Авто-вращение включено по умолчанию.
- Мышь: drag для ручного вращения, колесо для zoom (в интерактивном режиме).
- `q` / `Esc` — выход (интерактивный режим).

> В `--dump` режиме ввод не читается — программа просто рендерит один кадр.

## Как это работает

1. Вершины фигуры проецируются перспективой (`distance`/`focal`).
2. Рёбра разбиваются на `subdivisions` сегментов и растеризуются в Braille-сетку 2×4.
3. Z-buffer решает, какой сегмент ближе к камере.
4. Сетка конвертируется в Unicode Braille символы и выводится в терминал.

## Структура

```text
src/main.rs   # фигуры, проекция, растеризация, CLI, цикл рендера
```

## Проверка

```bash
cargo test
cargo run -- --dump --shape cube --cols 80 --rows 24
```

## Лицензия

MIT (см. [LICENSE](./LICENSE)).
