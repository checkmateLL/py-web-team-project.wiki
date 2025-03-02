```
git clone https://github.com/checkmateLL/py-web-team-project.git
```
```
cd path/to/your/project
```
```
poetry install
```
запуск та створення окремого контейнера PostgreSQL
```
docker run -d \
  --name postgres_db \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=mypassword \
  -e POSTGRES_DB=mydatabase \
  -p 5432:5432 \
  postgres:latest
```
запуск та створення окремого контейнера для Reids
```
docker run -d \
  --name redis_cache \
  -p 6379:6379 \
  redis:latest
```
налаштування для .env
```
# Python Path (зазвичай корінь проєкту)
# Python Path
PYTHONPATH=/app

# PostgreSQL
PG_DRIVER=postgresql
PG_USER=myuser
PG_PASSWORD=mypassword
PG_HOST=postgres  # name контейнера PostgreSQL
PG_PORT=5432
PG_DATABASE=mydatabase

# PostgreSQL Superuser
POSTGRES_USER=myuser
POSTGRES_PASSWORD=mypassword
POSTGRES_DB=mydatabase

# SQLAlchemy URL
SQLALCHEMY_DATABASE_URL=${PG_DRIVER}://${PG_USER}:${PG_PASSWORD}@${PG_HOST}:${PG_PORT}/${PG_DATABASE}
PG_URL=${SQLALCHEMY_DATABASE_URL}

# JWT
SECRET_KEY_JWT=supersecretkey
ALGORITHM=HS256

# Redis
REDIS_HOST=redis  # name контейнера Redis
REDIS_PORT=6379
REDIS_DB=0
REDIS_DECODE_RESPONSES=True
REDIS_PASSWORD=
REDIS_URL_CORS=redis://${REDIS_HOST}:${REDIS_PORT}/${REDIS_DB}

# SMTP особисті налаштування для сервіса відправки листів
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_email_password
MAIL_FROM=your_email@gmail.com
MAIL_FROM_NAME=YourApp
MAIL_SSL_TLS=False
MAIL_STARTTLS=True

# особисті налаштування для сервіса Cloudinary
CLD_NAME=
CLD_API_KEY=
CLD_API_SECRET=
```
налаштування alembic
```
alembic upgrade head
```
У випадку якщо раніше були мікріції можлива помилка (наявність типів [admin, moderator, user], потрібно вручну видили типи, і заново створити через міграцію alembic
``` sql
DROP TYPE IF EXISTS roleset;
```
або відредагувати файл міграції
# запуск проєкту в терміналі
```
fastapi dev app/main.py
```