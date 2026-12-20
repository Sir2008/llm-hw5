## 4 балла

Команды выполняются из папки starter.

.venv/bin/python server.py

Запускает сервер. На вызов ping через curl сервер ответил pong.

## 6 баллов

.venv/bin/python -m unittest discover -s tests -v

Запускает тесты. Все четыре прошли.

Поиск учитывает регистр. Для orbit вернулась аудитория Б-204, для ORBIT — «Клуб не найден».

## 8 баллов

Перед запуском контейнера нужно остановить сервер через Ctrl+C, чтобы освободить порт 8000.

docker --context colima-ipr5 build -t ipr5:local .

Собирает образ.

docker --context colima-ipr5 run --rm -d --name ipr5-clubs -p 127.0.0.1:8000:8000 ipr5:local

Запускает контейнер. Адрес сервера — http://127.0.0.1:8000/mcp.

docker --context colima-ipr5 ps --filter name=ipr5-clubs

Показывает запущенный контейнер. Поиск в контейнере тоже вернул Б-204 для orbit.

[Отчёт](report.md)
