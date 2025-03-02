## проблеми зі шляхом до модулів, пробуй команду
```
export PYTHONPATH=/path/to/your/py-web-team-project 
```
## не знаходить команду docker-compose up -d
```
docker compose up -d
```
## проблеми з біліоткеками
```
poetry install
```
або
```
poetry remove <name>
```
```
poetry add <name>
```
## в poetry є бібліотеки але код їх не бачить
```
poetry shell
```
або вибери віртуальне оточення в редакторі коду.
Приклад на VsCode
```
command+shift+p
select interpreter
вибери потрібний інтепретатор, назва віртуального оточення повинна співпадати як в терміналі
```

