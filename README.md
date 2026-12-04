# antigravity-lean-review

**Русский** | [English](./README.en.md)

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-On--Demand%20Skill-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-lean-review)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-lean-review/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-lean-review/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-lean-review?style=flat-square)](https://github.com/Tamat21/antigravity-lean-review/releases/latest)
[![Без зависимостей](https://img.shields.io/badge/%D0%97%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-Zero-blue?style=flat-square)](./plugin.json)
[![Эффект](https://img.shields.io/badge/%D0%91%D0%B0%D0%B3%D0%B8%20%D0%B2%D0%BD%D0%B5%20diff-100%25%20vs%2078%25%20%7C%200%20%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%20AGENTS.md-1A7F37?style=flat-square)](#показатели-и-экономия)

On-demand плагин и скилл `lean-review` для Google Antigravity. Объединяет жёсткое ревью изменений (с проверкой связанных вызывающих мест вне diff), аудит репозитория и сбор реестра техдолга по меткам `shortcut:` в один компактный навык без постоянных правил в `AGENTS.md`.

## Зачем нужен скилл

Обычное ревью от нейросети часто смотрит только на строки самого diff, пропускает сломанных вызывающих в соседних файлах и заливает чат вкусовщиной вроде «можно вынести в отдельный класс».

`antigravity-lean-review` меняет формат проверки:

1. Смотрит шире diff. Перед отчётом агент читает всех вызывающих изменённых функций, тесты и конфиг, чтобы поймать поломки в нетронутых файлах.
2. Проверяет в жёстком порядке приоритетов: `Bug → Risk (безопасность и потеря данных) → Scale (гонки, N+1, O(n²)) → Missing test → Speed → Lean (мёртвый код, дубли, лишние абстракции)`.
3. Режет воду фильтром конкретного кейса. Если агент не может назвать точный вход или ситуацию, на которых код ломается, замечание отбрасывается. Никакой вкусовщины по стилю.
4. Даёт короткий нумерованный отчёт. Три группы (`Must fix`, `Should fix`, `Nice to have`), сквозная нумерация (удобно ответить «почини 2 и 5») и 4 короткие строки на пункт: что делает код, в чём проблема, минимальный фикс и что будет, если пропустить.
5. Не трогает код сам и не грузит базовый промпт. Работает только на чтение и подключается по запросу — без файла `rules/AGENTS.md`, всего одно описание на `~60` токенов.

## Показатели и экономия

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="График эффективности antigravity-lean-review для Google Antigravity" src="./assets/savings-dark.svg" width="100%">
</picture>

Навык работает в первую очередь на качество ревью и экономию времени, но при этом окупает свой вес в промпте:

| Метрика | Значение | Источник |
| :--- | :--- | :--- |
| Обнаружение всех подсаженных проблем | `100%` (против `87%` без скилла) | Бенчмарк алгоритма Ponytail 5 |
| Поломки вне diff (в нетронутых файлах) | `100%` (против `78%` без скилла) | Бенчмарк алгоритма Ponytail 5 |
| Фоновый налог в промпте | `~60` токенов/ход (`+0.17M` кэша/нед, `0` правил `AGENTS.md`) | Замер по 2 780 ходам за 7 дней |
| Экономия времени и вывода на ревью | `~5–15 мин/нед`, `~0.5–1.5M` кэша и `~50–120k` вывода | Оценка по 9 реальным сессиям с ревью |

## Три режима в одном скилле

- Ревью изменений (по умолчанию): попросите проверить незакоммиченные правки, ветку, PR или конкретные файлы.
- Аудит репозитория или папки: агент сначала строит карту входов и потоков (в паре с `ast-grep outline`), оценивает ожидаемую нагрузку и выводит до 20 главных проблем.
- Реестр долгов `shortcut:`: собирает по репозиторию комментарии `shortcut: <предел>, <когда переделать>` (и старые `ponytail:`) в единый список и помечает `[no-trigger]` те, у которых не указан момент переделки.

## Структура репозитория

```text
antigravity-lean-review/
├── plugin.json                              # Манифест плагина Antigravity (без rules/AGENTS.md)
├── LICENSE                                  # Лицензия MIT (с указанием upstream)
├── README.md                                # Документация и инструкция по установке (RU)
├── README.en.md                             # Документация на английском (EN)
├── CHANGELOG.md                             # История версий
├── assets/
│   ├── savings-dark.svg                     # График для тёмной темы GitHub
│   └── savings-light.svg                    # График для светлой темы GitHub
└── skills/
    └── lean-review/
        ├── SKILL.md                         # Основной навык ревью и маршрутизатор (68 строк)
        └── references/
            └── audit-and-debt.md            # Режимы аудита репо и реестра shortcut: (34 строки)
```

## Установка

### Способ 1: глобальный плагин

Windows (PowerShell):

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-lean-review.git (Join-Path $pluginsDir "lean-review")
```

macOS и Linux:

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-lean-review.git ~/.gemini/config/plugins/lean-review
```

### Способ 2: только навык

Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/Tamat21/antigravity-lean-review.git "$env:TEMP\agy-lean-review"
Copy-Item -Recurse -Force "$env:TEMP\agy-lean-review\skills\lean-review" "$HOME\.gemini\config\skills\lean-review"
Remove-Item -Recurse -Force "$env:TEMP\agy-lean-review"
```

macOS и Linux:

```bash
tmp_dir=$(mktemp -d)
git clone --depth 1 https://github.com/Tamat21/antigravity-lean-review.git "$tmp_dir"
mkdir -p ~/.gemini/config/skills
cp -R "$tmp_dir/skills/lean-review" ~/.gemini/config/skills/lean-review
rm -rf "$tmp_dir"
```

Для одного проекта положите папку в `.agents/plugins/lean-review` или `.agents/skills/lean-review`.

## Серия скиллов экономии токенов для Google Antigravity

| Репозиторий | Задача | Подтверждённый эффект |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL и ленивый MCP-шлюз | `−24.9%` ходов, `−12.6%` квоты, `~2.7–4.1 ч` за 10 дней |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Минимальные полные правки без лишних чтений | `−18.6%` стоимости, `−20.5%` времени, `−32.7%` кода и тестов |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Тихий `PreToolUse`-хук на `read_file` и правила контекста | `−5–8%` квоты и `~1–1.5 ч` авто (`−10–15%` с `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST-поиск и пакетные codemod без MCP | `−35–60` ходов, `~8–15M` кэша и `~16–30 мин` за 7 дней |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand ревью diff, аудит репо (поломки вне diff) и учёт `shortcut:` | `100%` багов вне diff (vs `78%`), `~5–15 мин/нед`, 0 правил в `AGENTS.md` |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Защита Prompt Cache: Plan Mode `>=80K`, картинки `>=150K`, баннер TTL | `−5.4–7.6%` квоты авто (до `−10.1%` с TTL-подсказками) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand профайлер сессий, MCP-диета и замер «до / после» | Read-only аудит за 2 с, `0` правил в `AGENTS.md`, `0` хуков |

## Частые вопросы (FAQ)

**Почему в плагине нет `rules/AGENTS.md`?**
Ревью и аудит нужны не на каждом ходе, поэтому постоянное правило только зря ело бы контекст. Вся инструкция лежит в on-demand `SKILL.md`, а правила полного аудита и сбора `shortcut:` подгружаются отдельно из `references/audit-and-debt.md`.

**Меняет ли скилл код при запуске ревью?**
Нет. Все три режима работают строго на чтение и возвращают нумерованный список. Правки вносятся только после вашей команды (например, «почини 1 и 3»).

**Зачем нужны пометки `shortcut:`?**
В паре с `antigravity-lean-coding` (`v1.1.0`) осознанные упрощения помечаются комментарием `shortcut: <предел>, <когда переделать>`. Во время ревью такие места не попадают в ложные замечания (пока нагрузка не превысила предел), а режим реестра собирает их все одной командой.

## Благодарности и лицензия

Адаптировано на основе `ponytail-review`, `ponytail-audit` и `ponytail-debt` из [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT © Dietrich Gebert) с объединением в один on-demand скилл для Google Antigravity.

Проект распространяется под лицензией [MIT](LICENSE).
