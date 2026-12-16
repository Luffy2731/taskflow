# TaskFlow

Учебный сервис для проектов и задач: REST API на Flask с базой SQLite. Проект сделан в ходе лабораторных работ по дисциплине «Информационные технологии в профессиональной деятельности».

## Разделы

- [Описание API](API.md): все маршруты, примеры запросов и коды ответов
- [Исходный код](https://github.com/Luffy2731/taskflow)
- [Проверки CI](https://github.com/Luffy2731/taskflow/actions)

## Быстрый старт

```bash
git clone https://github.com/Luffy2731/taskflow.git
cd taskflow
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python backend/seed.py
python backend/app.py
```

После запуска API доступен по адресу `http://127.0.0.1:5000`.
