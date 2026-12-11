# terminal-polyhedron

Минималистичный 3D-вьюер каркасных многогранников прямо в терминале. Rust + Braille-субпиксели (2×4 точки на символ), перспектива, z-buffer и авто-подгонка под размер терминала.

![shape](https://img.shields.io/badge/shapes-cube%20%7C%20icosahedron%20%7C%20dodecahedron-7aa2f7)
![rust](https://img.shields.io/badge/Rust-2021%20edition-orange)
![license](https://img.shields.io/badge/license-MIT-green)

## Что умеет

- **Каркасный рендер** куба, икосаэдра и додекаэдра в alternate-screen TUI.
- **Braille-рисование** (`U+2800`) для более высокой эффективной детализации.
- **Перспективная проекция** + простой z-buffer.
- **Авто-fit** под текущий размер терминала (центрирование, пересчёт при resize/zoom).
- **Автовращение** и ручное управление с клавиатуры/мыши.
- **`--dump`** — отрисовать один кадр в stdout без TTY/raw mode (удобно для отладки/скриншотов в текст).

## Требования

- Rust toolchain (stable, edition 2021) — [rustup](https://rustup.rs/)
- Терминал с UTF-8 и поддержкой Braille-глифов

Зависимости Rust (`crossterm`, `clap`) подтягиваются Cargo автоматически.

## Быстрый старт

```bash
git clone https://github.com/Zisvit/terminal-polyhedron.git
cd terminal-polyhedron
cargo build --release
./target/release/terminal-polyhedron
```

Установка в Cargo bin:

```bash
cargo install --path .
terminal-polyhedron
```

## Использование

```bash
terminal-polyhedron [OPTIONS]
```

| Опция | По умолчанию | Описание |
|---|---:|---|
| `--shape <SHAPE>` | `dodecahedron` | `cube`, `icosahedron`, `dodecahedron` |
| `--fps <FPS>` | `120` | Целевой FPS |
| `--scale <SCALE>` | `1.0` | Множитель масштаба |
| `--distance <DIST>` | `5.0` | Дистанция камеры по Z |
| `--focal <FOCAL>` | `2.0` | Фокус перспективы |
| `--subdivisions <N>` | `2` (CLI) / `12` (runtime floor) | Подразбиение рёбер (больше = плавнее) |
| `--speed <RAD_S>` | `0.2` (CLI) / `0.8` (runtime) | Скорость автовращения (рад/с) |
| `--dump` | off | Один кадр в stdout (без TTY) |
| `--cols <N>` | `$COLUMNS`/80 | Колонки для `--dump` |
| `--rows <N>` | `$LINES`/24 | Строки для `--dump` |

> Примечание: при рендере применяется минимальный порог subdivisions для более гладких рёбер.

### Примеры

```bash
# интерактивный режим
terminal-polyhedron

# куб, медленнее
terminal-polyhedron --shape cube --speed 0.4

# один кадр без TTY
terminal-polyhedron --dump --cols 80 --rows 24 --shape dodecahedron
```

## Управление

| Ввод | Действие |
|---|---|
| `q` / `Esc` | Выход |
| `r` | Сброс вращения |
| Стрелки | Вращение по X/Y |
| `a` / `d` | Вращение по Z |
| `+` / `=` / `-` | Масштаб |
| ЛКМ drag | Вращение X/Y |
| ПКМ drag | Вращение Z |
| Scroll | Масштаб |

Поддержка мыши/тачпада зависит от терминала (mouse events в alternate-screen).

## Структура проекта

```text
src/
├── app.rs        # цикл приложения, ввод, pacing кадров
├── geometry.rs   # вершины/рёбра многогранников
├── lib.rs        # экспорт модулей
├── main.rs       # CLI, --dump
├── math.rs       # Vec3, вращение, проекция
├── render.rs     # Braille-растеризация, проекция, fit/центрирование
└── terminal.rs   # setup/restore терминала, mouse capture, события
```

## Проверка

```bash
cargo test
cargo build --release
```

## Лицензия

MIT — см. [LICENSE](LICENSE).
