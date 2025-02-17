# Start project
```
git clone https://github.com/checkmateLL/py-web-team-project.git
```
```
cd py-web-team-project
```
Create Image
```
docker build -t py-web-team-project-web:latest .
```
Create and start docker-compose with fastapi application 
```
docker-compose up -d
```
Open URL 
```
http://localhost:8000/
```