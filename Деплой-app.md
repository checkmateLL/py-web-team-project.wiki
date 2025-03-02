# У випадку деплою в docker-compose буде тільки контейнер з самим додатком.
PostgreSQL та Redis будуть праацювати на відалених серверах.
.env
```
SQLALCHEMY_DATABASE_URL=*postgresql+asyncpg + <url віддаленого сервіре PostgreSQL>
PG_URL=<url віддаленого сервіре PostgreSQL> 

SECRET_KEY_JWT=secret-key
ALGORITHM=HS256

CLD_NAME=додай свої данні сюди
CLD_API_KEY=додай свої данні сюди
CLD_API_SECRET=додай свої данні сюди

REDIS_HOST=додай свої данні сюди
REDIS_PORT=додай свої данні сюди
REDIS_DB=0
REDIS_DECODE_RESPONSES=True
REDIS_PASSWORD=додай свої данні сюди


MAIL_SERVER=smtp.meta.ua
MAIL_PORT=465
MAIL_USERNAME=додай свої данні сюди
MAIL_PASSWORD=додай свої данні сюди
MAIL_FROM=додай свої данні сюди
MAIL_FROM_NAME=PhotoShare
MAIL_SSL_TLS=True
MAIL_STARTTLS=False
```
Dockerfile
```
FROM python:3.11-slim
WORKDIR /app

RUN pip install poetry

RUN apt-get update && apt-get install -y \
    libmagic1 libmagic-dev file \
    netcat-openbsd \
    && rm -rf /var/lib/apt/lists/*


COPY pyproject.toml poetry.lock ./


RUN poetry config virtualenvs.create false && poetry install --no-root


COPY . .
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 8000
ENTRYPOINT ["/entrypoint.sh"]

```
docker-compose.yaml
```
services:
  web:
    build: .
    container_name: photoshare_web
    image: py-web-team-project-web:latest
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    env_file: 
      - .env
    networks:
      - app_network
   
networks:
  app_network:
    driver: bridge
```
entrypoint.sh
```
#!/bin/sh

export $(grep -v '^#' .env | xargs)

DB_HOST=$(echo $SQLALCHEMY_DATABASE_URL | awk -F'[@]' '{print $2}' | cut -d'/' -f1)
echo "Waiting for database to be ready..."
while ! nc -z $DB_HOST 5432; do
  sleep 1

done

echo "Database is ready!"
poetry run alembic upgrade head
exec poetry run uvicorn app.main:app --host 0.0.0.0 --port 8000
```
# при редейлої та зміні таблиць потрібно вручну стоворити міграцію
вони заюзається автоматично через entrypoint.sh