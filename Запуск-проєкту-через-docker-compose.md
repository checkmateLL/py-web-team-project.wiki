```
git clone https://github.com/checkmateLL/py-web-team-project.git
```
```
cd path/to/your/project
```
```
poetry install
```
налаштування .env
```
# Python Path (зазвичай корінь проєкту)
# Python Path
PYTHONPATH=/app

# PostgreSQL
PG_DRIVER=postgresql
PG_USER=myuser
PG_PASSWORD=mypassword
PG_HOST=db  # name контейнера в docker-compose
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
docker-compose повинен бути такого вигляду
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
    depends_on:
      - redis
    networks:
      - app_network
   
  db:
    image: postgres:15
    restart: always
    container_name: postgres_container
    env_file:
      - .env
    ports:
      - "${PG_PORT:-5432}:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app_network
    healthcheck:  
      test: ["CMD-SHELL", "pg_isready -U ${PG_USER} -d ${PG_DATABASE}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:latest
    container_name: redis_container
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - app_network

networks:
  app_network:
    driver: bridge

volumes:
  postgres-data:
  redis-data:
```
Dockerfile має бути такого вигляду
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
entrypoint.sh має бути такого вигляду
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
створення docker image проекту, Dcokerfile вже є в локильному ропозиторії, виконай команду в терміналі:
```
docker build -t py-web-team-project-web:latest .
```
підняття docker-compose з 3-a контейнерами, виконай команду
```
docker-compose up -d
```
після успушно запуску application доступний по адресі, перейди за лінкою

<img width="246" alt="Снимок экрана 2025-03-02 в 13 20 21" src="https://github.com/user-attachments/assets/4445ba21-d6f8-4ebb-9183-9ef1d4baa7d6" />

