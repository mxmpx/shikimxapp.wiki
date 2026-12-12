# Быстрый старт и установка

## Системные требования

- **Python 3.12 или 3.13**
- **Node.js 20+** и **npm**
- **FFmpeg** в `PATH` (требуется для ремукса скачиваемых HLS-серий в `.mp4`)
- **Git**

---

## Локальная установка

### 1. Клонирование репозитория

```bash
git clone https://github.com/mxmpx/shikimxapp.git
cd shikimxapp
```

### 2. Виртуальное окружение Python

```powershell
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Настройка `.env`

Создайте `.env` на основе `.env.example` (подробности на странице [Настройка переменных окружения (.env)](Настройка-переменных-окружения-(.env))).

### 4. Сборка фронтенда

```bash
npm --prefix frontend install
npm run build
```

Команда `npm run build` компилирует React-приложение в `static/dist/`, который Flask раздаёт автоматически.

### 5. Запуск сервера

```bash
python run.py
```

Откройте [http://127.0.0.1:5000](http://127.0.0.1:5000).

---

## Запуск в Docker

```bash
docker-compose up -d --build
```

Остановка и просмотр логов:

```bash
docker-compose logs -f
docker-compose down
```

Docker-образ собирает фронтенд в Node-стадии и запускает Flask через Gunicorn (данные SQLite сохраняются в volume `/app/data/app.db`).
