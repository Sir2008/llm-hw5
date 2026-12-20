Запуск из папки starter с Python 3.14

```
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py
```

Адрес сервера — http://127.0.0.1:8000/mcp

Тесты

```
.venv/bin/python -m unittest discover -s tests -v
```
