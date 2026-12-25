# Блогикум

Блог на Django с профилями, публикациями с изображениями и комментариями.

Для локального запуска нужен Python 3.12. Из корня репозитория в виртуальном окружении выполните:

```bash
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Команда `python -m pytest` запускает автотесты.
