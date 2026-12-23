# Shiki MX App Wiki

Документация веб-клиента **Shiki MX App (v2.16.0)** для [Shikimori](https://shikimori.one): установка, настройка OAuth 2.0 (Shikimori и Google), Web Push (FCM), интеграции с Google Диском и Календарём, руководство по плееру `ShikiPlayer`, встроенной читалке манги, менеджеру загрузок, центру настроек и архитектуре проекта.

---

## Разделы документации

### 1. [Быстрый старт и установка](Setup-and-Installation)
- Требования: Python 3.12/3.13, Node.js 20+, FFmpeg и Java 21 *(опционально для читалки манги `manga-bridge`)*
- Локальная установка, сборка React-фронтенда и JVM-моста `manga-bridge`
- Запуск через `python run.py` или Docker Compose (все зависимости из коробки)

### 2. [Настройка переменных окружения (.env)](Настройка-переменных-окружения-(.env))
- Регистрация OAuth-приложений **Shikimori** и **Google** (включая Google One Tap, Диск и Календарь)
- Настройка **Firebase Cloud Messaging (FCM)** для Web Push-уведомлений
- Описание всех переменных `.env` (сессии, OAuth, артворк/расписание, БД, прокси, Gunicorn) и диагностика запуска

### 3. [Руководство пользователя](User-Guide)
- Авторизация **Shikimori OAuth 2.0** и **Google OAuth / One Tap** (вход в 1 клик, облачные списки в SQLite и бэкап в Google Диск)
- Встроенный плеер `ShikiPlayer` (AniLiberty, Dream Cast, SameBand, AnimeVost, Kodik, AnimeGo, YummyAnime; HLS/MP4, ускоренная перемотка, Media Session API, режимы TV и кинотеатра `T`, Auto-Next, автопропуск OP/ED, авто-отметка ≥ 85%, PiP)
- Встроенная читалка манги на базе `kotatsu-parsers-redo` (990+ источников, вебтун и страницы)
- Менеджер загрузок серий и сезонов (AES-128 → MP4 через FFmpeg)
- Колокольчик онгоингов, **Web Push (FCM)**, кнопка **«В Google Календарь»**, PWA, Центр настроек и горячие клавиши (`Ctrl+K`, `?`)

### 4. [Архитектура и разработка](Architecture-and-Development)
- Стек: Flask 3.x (**21 Blueprint**, 18 сервисов) + React 19 / TypeScript 5.7 / Vite 8 / Tailwind CSS v4 + Kotlin/JVM 21 (`manga-bridge`)
- Двухуровневый SWR-кэш, 5-уровневый фоллбэк обложек и кадров (`/cache/img`), локальные аккаунты Google и Mobile/Desktop Bearer Token API (`smx_...`)
- Команды разработки, линтинг и тестирование (`pytest -v`, Vitest, Playwright E2E)

### 5. [Частые вопросы (FAQ)](FAQ)
- Отличие входа через Google от Shikimori, ошибки OAuth (`redirect_uri`) и лимиты `429`
- Настройка Java 21 (`manga-bridge`), FFmpeg, Web Push (FCM) и Google Диска
- Очистка кэша, таймкодов и обновление PWA / Service Worker

---

## Полезные ссылки

- [Рабочий сайт (shikimxapp.online)](https://shikimxapp.online)
- [Репозиторий Shiki MX App](https://github.com/mxmpx/shikimxapp)
- [Обсуждения сообщества (Discussions)](https://github.com/mxmpx/shikimxapp/discussions)
- [История изменений (app_info.txt)](https://github.com/mxmpx/shikimxapp/blob/main/app_info.txt)
- [OAuth-приложения Shikimori](https://shikimori.one/oauth/applications)
- [Google Cloud Console (Credentials)](https://console.cloud.google.com/apis/credentials)
