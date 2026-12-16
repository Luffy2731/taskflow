# TaskFlow

[![CI](https://github.com/Luffy2731/taskflow/actions/workflows/ci.yml/badge.svg)](https://github.com/Luffy2731/taskflow/actions/workflows/ci.yml)

## О проекте

TaskFlow — учебный REST API на Flask для учёта проектов и задач. Данные хранятся в SQLite, работа с базой идёт через Flask-SQLAlchemy.

Документация опубликована на сайте: https://luffy2731.github.io/taskflow/

## Возможности

- задачи: список, создание, просмотр, изменение и удаление;
- проекты и список задач конкретного проекта;
- комментарии к задаче;
- регистрация и вход, пароли хранятся только в виде bcrypt-хеша;
- ответы об ошибках в JSON и журнал `backend/app.log`.

## Установка

Нужен Python 3.10 или новее.

```bash
git clone https://github.com/Luffy2731/taskflow.git
cd taskflow
python -m venv venv
```

Активируйте окружение и поставьте зависимости:

```bash
# Windows (cmd)
venv\Scripts\activate
# Linux или macOS
source venv/bin/activate

python -m pip install -r requirements.txt
```

## Запуск

```bash
python backend/seed.py   # учебные проекты и задачи, один раз
python backend/app.py    # сервер на http://127.0.0.1:5000
```

Проверка: откройте в браузере http://127.0.0.1:5000/tasks. Режим отладки Flask включается переменной окружения `FLASK_DEBUG=1`.

## API

Все маршруты, тела запросов и коды ответов описаны в [docs/API.md](docs/API.md). Готовые запросы для Postman лежат в `docs/TaskFlow.postman_collection.json`.

## CI

При каждом push и Pull Request GitHub Actions устанавливает зависимости, проверяет синтаксис (`compileall`) и стиль кода (`flake8`). Результаты запусков: [вкладка Actions](https://github.com/Luffy2731/taskflow/actions).

## Структура

```
taskflow/
├── backend/
│   ├── app.py        # приложение Flask и маршруты задач, проектов, комментариев
│   ├── auth.py       # регистрация и вход (Blueprint /auth)
│   ├── models.py     # модели Project, Task, Comment, User
│   ├── schema.sql    # триггер updated_at
│   └── seed.py       # учебные данные
├── docs/             # сайт документации (GitHub Pages)
├── .github/workflows/ci.yml
└── requirements.txt
```

История изменений: [CHANGELOG.md](CHANGELOG.md).
