# Архитектура и разработка

## Технологический стек

- **Backend:** Python 3.12/3.13, Flask 3.x (17 Blueprints в `routes/`), Gunicorn, SQLite 3 (WAL mode), Shikimori GraphQL & REST API.
- **Frontend:** React 19, TypeScript 5.7, Vite 8, Tailwind CSS v4, `hls.js`, Tabler Icons (`frontend/`).
- **Медиа и безопасность:** FFmpeg (ремукс локальных файлов HLS → MP4), `cryptography` (AES-128), Content Security Policy (CSP), SSRF-валидация исходящих URL.

---

## Сервисный слой (`services/`)

- `api_client.py` — HTTP-клиент Shikimori с ретраями и обработкой `429`.
- `tiered_cache.py`, `cache_utils.py`, `rates_cache.py` — двухуровневый SWR-кэш (RAM + SQLite) и синхронная инвалидация списков.
- `poster_resolver.py`, `external_scores.py`, `formatters.py` — пакетное обогащение постеров (GraphQL), внешние оценки и нормализация данных.
- `video_aggregator.py`, `anilibria_client.py` — сбор потоков из Kodik, AnimeGo, AniLibria, YummyAnime и дедупликация озвучек.
- `stream_resolver.py`, `video_download.py` — валидация потоков, проксирование `.m3u8` и многопоточный менеджер загрузок.

---

## Команды разработки

### Режим разработки (HMR)

```bash
# Терминал 1 — Flask API (:5000)
python run.py

# Терминал 2 — Vite Dev Server (:5173 с прокси /api и /static)
npm run dev
```

### Проверки перед коммитом

```bash
# Frontend: TypeScript + Stylelint + production-сборка в static/dist/
npm run lint
npm run build

# Backend: полный набор тестов (67 тестов)
pytest -v
```

### Важные правила

- После любых изменений в `frontend/` пересобирайте `static/dist/` (`npm run build`).
- Версия и история изменений хранятся в `app_info.txt` (единый источник правды для `/api/about` и секции `## 🆕 Последние изменения` в `README.md`). После правки `app_info.txt` перезапускайте Flask.
- Подробная схема каталогов находится в [DEVELOPMENT.md](https://github.com/mxmpx/shikimxapp/blob/main/DEVELOPMENT.md).
