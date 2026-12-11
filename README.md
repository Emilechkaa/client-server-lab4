# Практическая работа №4

Клиент-серверное приложение для управления списком задач (Python + Flask + HTML/JS + Nginx).

## Маршруты API
- `GET /apihealth` — проверка состояния сервера
- `GET /api/tasks` — получение списка задач в JSON
- `POST /api/tasks` — добавление новой задачи

## Инструкция по запуску
1. Создать и активировать виртуальное окружение:
   `python3 -m venv venv && source venv/bin/activate`
2. Установить зависимости:
   `pip install -r requirements.txt`
3. Запустить сервер:
   `python app.py`
