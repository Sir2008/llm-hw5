ДЗ 5. Отчёт на 10 баллов

Сначала на сервере был только ping. В его inputSchema поле properties пустое, а списка required нет. Поэтому в arguments можно передать {}. На уведомление сервер ответил HTTP 202 без тела, а на ping вернул pong.

[Четыре команды curl и ответы сервера](checks.txt#L1)

Функция lookup_club_room ищет точное совпадение club_id в расписании и возвращает поле room. Для orbit получилось «Б-204», а для ORBIT — «Клуб не найден», потому что регистр важен. В обоих случаях isError равен false. Все четыре теста прошли.

[Тесты, список инструментов и оба вызова](checks.txt#L83)

Контейнер работал на Mac в виртуальной машине Colima. Образ собирался из папки starter.

```
docker --context colima-ipr5 build -t ipr5:local .
docker --context colima-ipr5 run --rm -d --name ipr5-clubs -p 127.0.0.1:8000:8000 ipr5:local
```

[Вывод docker ps и проверка поиска в контейнере](checks.txt#L120)

Клиент Codex CLI подключался к серверу clubs по адресу http://127.0.0.1:8000/mcp.

Вопрос — «Где встречается клуб с идентификатором orbit?»

```
Called clubs.lookup_club_room({"club_id":"orbit"})
  └ Б-204
```

Ответ — «Клуб orbit встречается в аудитории Б-204».
