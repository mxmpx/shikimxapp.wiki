# Архитектура и разработка

## Технологический стек

- **Backend:** Python 3.12/3.13, Flask 3.x (**21 Blueprint** в `routes/`), Gunicorn, SQLite 3 (WAL mode: `users`, `user_settings`, `api_cache`, `local_user_rates`, `local_user_favourites`, `local_user_history`, подписки Web Push и мобильные токены), Shikimori GraphQL & REST API, Google OAuth / Drive / Calendar, Firebase Admin SDK (FCM).
- **Frontend:** React 19, TypeScript 5.7, Vite 8, Tailwind CSS v4, `hls.js`, Tabler Icons (`frontend/`, 18 экранов `views/` + компоненты и PWA/Service Worker `v14`).
- **Читалка манги:** Kotlin / JVM 21, Javalin 6, `kotatsu-parsers-redo` (991 источник) в каталоге `manga-bridge/`.
- **Медиа и безопасность:** FFmpeg (ремукс локальных файлов HLS → MP4), `cryptography` (AES-128), 5-уровневый фоллбэк обложек/кадров с дисковым кэшем (`static/img_cache/`, `/cache/img`), Content Security Policy (CSP), CSRF- и SSRF-валидация исходящих URL.

---

## Маршруты (`routes/`, 21 Blueprint)

- `auth.py`, `profile.py`, `settings.py` — Shikimori & Google OAuth 2.0, Google One Tap, Mobile/Desktop Auth (`/login/mobile`, `/api/mobile/auth/exchange`, `/api/mobile/auth/google`), профиль, статистика и раздача SPA.
- `rates.py`, `favourites.py`, `history.py`, `friends.py` — списки (Shikimori v2 и локальная БД Google-аккаунтов), избранное, история, друзья.
- `anime.py`, `enrich.py`, `manga.py`, `manga_reader.py`, `media.py` — потоки и `/api/video/proxy`, загрузки, ленивое обогащение секций (`/api/anime/<id>/enrich?section=...`), `/artwork`, `/screenshots_fallback`, мост читалки манги и кэш изображений `/cache/img`.
- `explore.py`, `catalog.py`, `calendar.py`, `search.py`, `forum.py`, `news.py`, `about.py` — витрина, каталоги, календарь, поиск, сообщество и `/api/about`.
- `push.py`, `google_integrations.py` — Web Push-подписки Firebase (FCM), облачный бэкап в Google Диск (`drive.appdata`) и экспорт событий онгоингов в Google Календарь.

---

## Сервисный слой (`services/`, 18 модулей)

- `api_client.py`, `tiered_cache.py`, `cache_utils.py`, `rates_cache.py` — HTTP-клиент Shikimori с ретраями и обработкой `429`, двухуровневый SWR-кэш (RAM + SQLite) и синхронная инвалидация списков.
- `local_account_service.py`, `mobile_auth_service.py`, `google_workspace_service.py`, `fcm_service.py` — локальные списки/история Google-аккаунтов, токены `Bearer smx_...`, интеграция с Google Диском и фоновая рассылка Web Push (FCM).
- `poster_resolver.py`, `external_scores.py`, `formatters.py`, `anime_enrich_service.py`, `op_ed_service.py` — 5-уровневый фоллбэк обложек (`AniList → Ani.zip → Kitsu → Jikan/MAL → Shikimori GraphQL`), обогащение метаданными, OP/ED, AniSkip и внешние рейтинги.
- `video_aggregator.py`, `anilibria_client.py`, `stream_resolver.py`, `video_download.py` — сбор потоков (AniLiberty, Dream Cast, SameBand, AnimeVost, Kodik, AnimeGo, YummyAnime), приоритетная отдача HLS-сегментов (`_PREFETCH_AHEAD = 2`) и многопоточный менеджер загрузок.
- `manga_bridge.py` — клиент локального JVM-моста `kotatsu-parsers-redo` (`127.0.0.1:8091`).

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
# Frontend: проверка типов TypeScript, Stylelint, Vitest и production-сборка в static/dist/
npm run lint
npm --prefix frontend run test
npm run build

# E2E-тесты плеера (Chromium, 390px и 1366px)
npm run test:e2e

# Backend: полный набор тестов Pytest
pytest -v
```

### Важные правила

- После любых изменений в `frontend/` пересобирайте `static/dist/` (`npm run build`).
- Версия и история изменений хранятся в `app_info.txt` (единый источник правды для `/api/about` и секции `## 🆕 Последние изменения` в `README.md`). После правки `app_info.txt` перезапускайте Flask.
- Подробная схема каталогов находится в [DEVELOPMENT.md](https://github.com/mxmpx/shikimxapp/blob/main/DEVELOPMENT.md).
