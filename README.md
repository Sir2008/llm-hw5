## 4 балла

Все команды выполняются из папки starter. Для запуска нужен Python 3.14.

```
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py
```

На вызов ping сервер ответил pong.

## 6 баллов

```
.venv/bin/python -m unittest discover -s tests -v
```

Все четыре теста прошли. Для orbit поиск вернул Б-204, для ORBIT — «Клуб не найден».

## 8 баллов

Для запуска в Docker сначала нужно освободить порт 8000. Остановить локальный сервер можно через Ctrl+C.

```
docker build -t ipr5:local .
docker run --rm -d --name ipr5-clubs -p 127.0.0.1:8000:8000 ipr5:local
docker ps --filter name=ipr5-clubs
```

Адрес сервера — http://127.0.0.1:8000/mcp

[Отчёт](report.md)
