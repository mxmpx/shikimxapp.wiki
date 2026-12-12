# Shiki MX App Wiki

Документация веб-клиента **Shiki MX App** для [Shikimori](https://shikimori.one): установка, настройка OAuth 2.0, руководство по плееру `ShikiPlayer`, менеджеру загрузок, центру настроек и архитектуре проекта.

---

## Разделы документации

### 1. [Быстрый старт и установка](Setup-and-Installation)
- Требования: Python 3.12/3.13, Node.js 20+, FFmpeg
- Локальная установка и сборка React-фронтенда
- Запуск через `python run.py` или Docker Compose

### 2. [Настройка переменных окружения (.env)](Настройка-переменных-окружения-(.env))
- Регистрация OAuth-приложения на Shikimori
- Описание всех переменных `.env` (сессии, OAuth, БД, прокси, Gunicorn)
- Проверка запуска по блоку диагностики

### 3. [Руководство пользователя](User-Guide)
- Авторизация Shikimori OAuth 2.0 и управление списками
- Встроенный плеер `ShikiPlayer` (HLS/MP4, Auto-Next, автопропуск OP/ED, авто-отметка ≥ 85%, PiP)
- Менеджер загрузок серий и сезонов (FFmpeg → MP4)
- Колокольчик новых серий онгоингов, Центр настроек и горячие клавиши (`Ctrl+K`, `?`)

### 4. [Архитектура и разработка](Architecture-and-Development)
- Стек: Flask 3.x (17 Blueprints) + React 19 / TypeScript / Vite 8 / Tailwind CSS v4
- Сервисный слой (`services/`), двухуровневый SWR-кэш и агрегатор потоков
- Команды разработки, линтинг и тестирование (`pytest -v`)

### 5. [Частые вопросы (FAQ)](FAQ)
- Ошибки OAuth (`redirect_uri`), сохранение сессий и лимиты `429`
- Настройка FFmpeg для скачивания серий
- Очистка кэша, таймкодов и Service Worker

---

## Полезные ссылки

- [Репозиторий Shiki MX App](https://github.com/mxmpx/shikimxapp)
- [История релизов (GitHub Releases)](https://github.com/mxmpx/shikimxapp/releases)
- [OAuth-приложения Shikimori](https://shikimori.one/oauth/applications)
