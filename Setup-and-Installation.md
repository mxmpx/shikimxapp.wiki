# Быстрый старт и установка

## Системные требования

- **Python 3.12 или 3.13**
- **Node.js 20+** и **npm**
- **FFmpeg** в `PATH` (требуется для ремукса скачиваемых HLS-серий в `.mp4`)
- **Java 21 (JDK/JRE)** *(опционально — для встроенной читалки манги `manga-bridge` на базе `kotatsu-parsers-redo`)*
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

Создайте `.env` в корне проекта на основе `.env.example` (подробное описание всех ключей — на странице [Настройка переменных окружения (.env)](Настройка-переменных-окружения-(.env))).

> [!TIP]
> Даже без OAuth-ключей приложение запускается и работает в гостевом режиме (каталоги, поиск, календарь, плеер, загрузки и локальные настройки).

### 4. Сборка фронтенда

```bash
npm --prefix frontend install
npm --prefix frontend run build
```

*(Также можно использовать корневой алиас `npm run build`.)* Команда компилирует React-приложение в `static/dist/`, который Flask раздаёт автоматически.

### 5. Сборка моста читалки манги *(опционально, требуется Java 21)*

```powershell
# Windows (PowerShell)
cd manga-bridge
.\gradlew.bat shadowJar
cd ..
```

```bash
# Linux / macOS
cd manga-bridge
./gradlew shadowJar
cd ..
```

После сборки `manga-bridge/build/libs/manga-bridge-all.jar` Flask автоматически поднимает локальный JVM-мост (`127.0.0.1:8091`) при первом открытии читалки манги.

### 6. Запуск сервера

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

Многостадийный Docker-образ автоматически собирает React-бандл (Node 24) и JVM-мост `manga-bridge` (Java 21), включает FFmpeg и Java 21 JRE и запускает Flask через Gunicorn — загрузка серий и встроенная читалка манги работают из коробки. Данные SQLite сохраняются в volume `/app/data/app.db`.
