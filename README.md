# 2026-VK-EDU-Web-11-Drachev-I

### Для запуска через Docker:

1) Создайте .env

```bash
cat .env.example > .env
```

2) Запустите docker-compose

```bash
docker-compose up -d
```

4) Сайт будет доступен на `http://localhost:8000`

---

### Для локального запуска:

1) Python >= 3.12

2) Создайте виртуальное окружение

```bash
python -m venv venv
```

3) Активируйте вирутальное окружение

```bash
source venv/bin/activate
```

2) Установите зависимости

```bash
pip install -r requirements.txt
```


3) Создайте .env

```bash
cat .env.example > .env
``` 

4) Запустите dev зависимости

```bash
docker-compose -f docker-compose.dev.yml up -d
```

5) Примените миграции

```bash
python3 manage.py migrate
```

6) Запустите приложение

```bash
python manage.py runserver
```

7) Сайт будет доступен на `http://localhost:8000`