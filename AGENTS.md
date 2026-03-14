# AGENTS.md — TGStat Analytics System

## Project overview

Python CLI-скрипт для автоматического сбора аналитики Telegram-канала **@zvuk_jobs** (Звук Tech) через TGStat API и записи в Google Sheets. Автор — Никита, DevRel в Звук, уровень Python начинающий. Код должен быть простым, читаемым, без магии.

Полная спецификация: `PRD.md` (v1.2).

## Goals (KPI Q1 2026)

- **KPI 1.1**: Система сбора данных — таблица + автологирование через скрипт
- **KPI 1.2**: Подключить TGStat API, собрать исторические данные (68+ постов с ноября 2023)
- **KPI 1.3**: Ретроспективный анализ 50+ постов, выделить топ-10 / худшие-10 по i-Score
- **KPI 2.2**: Дашборд с ER > 6.5%, счётчик постов с ER > 6%
- **KPI 2.3**: Отслеживание виральности через Shares + mentions_count

## Tech stack

- **Python** — локальный запуск через CLI, без сервера/cron/Docker
- **TGStat API** — тариф S (6 000 запросов/мес)
- **Google Sheets** — structured table (typed columns), библиотека `gspread`
- **Зависимости**: `requests`, `gspread`, `google-auth`, `pyyaml`, `pytz`

## Architecture

```
tgstat_sync.py          # Точка входа: --own / --retro / --dashboard / --force
├── tgstat_client.py    # TGStat API wrapper (posts/get, posts/stat, channels/*)
├── sheets_client.py    # Google Sheets read-modify-write (gspread)
├── transformers.py     # Преобразования: unix→datetime, first_line, media_type_map
├── retro.py            # Ретроспектива: топ/худшие, tier-маркировка
├── config.yaml         # Секреты и настройки (в .gitignore)
├── credentials.json    # Google SA ключ (в .gitignore)
└── logs/               # Логи запусков
```

## Invariants — что ВСЕГДА должно быть правдой

### Data integrity
- **Ручные колонки НИКОГДА не перезаписываются**: `Theme`, `CTA`, `Format`, `Channels`, `Weekday`, `i-Score`
- **`Line` заполняется только если пустой** (OQ-4 закрыт) — сохраняем ручные правки
- **Upsert по `id`** — повторный запуск не дублирует строки
- **Удалённые посты не удаляются из таблицы** — ставим `is_deleted=TRUE`, сохраняем метрики

### API correctness
- **`posts/get`** возвращает контент (text, date, media_type, forwarded_from, is_deleted)
- **`posts/stat`** возвращает ТОЛЬКО метрики (viewsCount, reactionsCount, commentsCount, forwardsCount, mentionsCount)
- **Для backfill нужны ОБА вызова** на пост. Для новых постов из `channels/posts` — только `posts/stat`
- **`Shares` = `forwardsCount`** (репосты в каналы), НЕ `sharesCount` (DM-пересылки)
- **`usage/stat` бесплатный** — не расходует квоту
- **`forwarded_from`** — числовой ID канала, не username

### Google Sheets
- Таблица `TGStat` — это **structured table** с типизированными колонками
- Даты (`Date_time`, `updated_at`) писать как serial numbers для Sheets API
- Чекбоксы (`is_deleted`, `is_album`) писать как `TRUE`/`FALSE`
- Числа (`Views`, `Reactions`, etc.) писать как числа, не строки
- Текст (`forwarded_from`, `media_type`, `tier`) писать как строки
- Dropout-колонки (`CTA`, `Format`, `Channels`) — скрипт НИКОГДА не трогает
- Использовать batch read-modify-write (один read + один write за запуск)

### API field mapping

| Колонка таблицы | Поле API | Метод |
|---|---|---|
| `Views` | `viewsCount` | `posts/stat` |
| `Reactions` | `reactionsCount` | `posts/stat` |
| `Comments` | `commentsCount` | `posts/stat` |
| `Shares` | `forwardsCount` | `posts/stat` |
| `mentions_count` | `mentionsCount` | `posts/stat` |
| `Date_time` | `date` (unix) | `posts/get` / `channels/posts` |
| `Line` | `text` (до первого `\n`) | `posts/get` / `channels/posts` |
| `Full_text` | `text` | `posts/get` / `channels/posts` |
| `media_type` | `media.media_type` | `posts/get` / `channels/posts` |
| `forwarded_from` | `forwarded_from` | `posts/get` / `channels/posts` |
| `is_deleted` | `is_deleted` | `posts/get` / `channels/posts` |

### media_type mapping

| API value | Table value |
|---|---|
| `mediaPhoto` | `photo` |
| `mediaVideo` | `video` |
| `mediaDocument` | `document` |
| `mediaPoll` | `poll` |
| `mediaRoundVideo` | `round_video` |
| no media | `text` |
| album (grouped_id) | `album` |

## Smart update logic

- `updated_at` пустой → всегда обновлять (первый backfill)
- Пост моложе 30 дней (`backfill_max_age_days`) → обновлять
- Пост старше 30 дней → пропустить (метрики стабильны)
- `--force` → обновить ВСЕ посты принудительно

## Sheets structure

3 листа в Google Sheets:
- **`TGStat`** — основная таблица постов (structured table, 22 колонки)
- **`subscribers_daily`** — накопление истории подписчиков (date + subscribers_count, upsert по дате)
- **`dashboard`** — агрегированные показатели канала

## Config and secrets

Файлы НЕ коммитятся (в `.gitignore`):
- `config.yaml` — токен TGStat, spreadsheet_id, настройки
- `credentials.json` — Google Service Account ключ

## Error handling

- HTTP 429 → немедленная остановка, сохранение собранных данных
- HTTP 5xx → retry ×3 с экспоненциальной задержкой
- Удалённый пост → `is_deleted=TRUE`, пропуск `posts/stat`
- Пост без текста → `Line` пусто, `media_type` по `media.media_type`
- Google Sheets 429 → ждём 60 сек, retry

## Do NOT

- Не усложнять архитектуру — простота важнее элегантности
- Не добавлять серверную инфраструктуру, cron, Docker
- Не трогать лист «Анализ конкурентов»
- Не хранить `views_per_hour` (вне скоупа v1.0)
- Не использовать классы где хватит функций
- Не записывать данные в dropdown-колонки
