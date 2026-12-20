# Отчет по ДЗ 5

Я нарешал на **<8>**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
команда
    curl -i http://127.0.0.1:8000/mcp \
        -X POST \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -d @initialize.json

ответ
    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:13:20 GMT
    server: uvicorn
    content-type: application/json
    content-length: 275

    {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}%   

- `notifications/initialized`: моя команда и HTTP-статус
команда
    curl -i http://127.0.0.1:8000/mcp \
        -X POST \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -H 'MCP-Protocol-Version: 2025-11-25' \
        -d @initialized.json

ответ

    HTTP/1.1 202 Accepted
    date: Sun, 20 Dec 2026 12:13:35 GMT
    server: uvicorn
    content-type: application/json
    content-length: 0

- `tools/list`: моя команда и ответ
команда
    curl -i http://127.0.0.1:8000/mcp \
        -X POST \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -H 'MCP-Protocol-Version: 2025-11-25' \
        -d @list.json

ответ
    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:13:45 GMT
    server: uvicorn
    content-type: application/json
    content-length: 767

    {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%  

- `tools/call`: моя команда и ответ
команда

    curl -i http://127.0.0.1:8000/mcp \
        -X POST \
        -H 'Content-Type: application/json' \
        -H 'Accept: application/json, text/event-stream' \
        -H 'MCP-Protocol-Version: 2025-11-25' \
        -d @call.json

вывод
    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:29:53 GMT
    server: uvicorn
    content-type: application/json
    content-length: 131

    {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}%  

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
у ping в inputSchema поле properties пустое, type имеет значение object. Поэтому функции не не нужны аргументы, и в tools/call можно передать пустой arguments: {}

## 6. Поиск аудитории на localhost
в tools дописана простая функция в теле lookup_club_room на поиск совпадения club_id с значением в расписании, в server эта функция зарегистрирована
- Вывод тестов:
    test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
    test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
    test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
    test_ping (test_ping.PingTests.test_ping) ... ok

    ----------------------------------------------------------------------
    Ran 4 tests in 0.000s

    OK


- Список инструментов после регистрации поиска:
был перезапущен сервер после изм. в server
    curl -i http://127.0.0.1:8000/mcp \
    -X POST \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    -d @list.json

вывод
    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:41:22 GMT
    server: uvicorn
    content-type: application/json
    content-length: 767

    {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}%  


- Мои вызовы для `orbit` и `ORBIT` и оба результата:
команда orbit
    curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d @orbit.json

вывод

    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:45:32 GMT
    server: uvicorn
    content-type: application/json
    content-length: 135

    {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}%  

команда orbit_upper(ORBIT)
    curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d @orbit_upper.json

вывод

    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:46:52 GMT
    server: uvicorn
    content-type: application/json
    content-length: 175

    {"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}%                


## 8. Контейнер на ВМ
использовала локальный ноутбук и docker desktop

- Мои команды сборки и запуска:

создан Dockerfile по шаблону из задания
команда сборки образа
    docker build -t ipr5-mcp .

вывод сборки
[+] Building 19.1s (10/10) FINISHED                 docker:desktop-linux
 => [internal] load build definition from Dockerfile                0.0s
 => => transferring dockerfile: 260B                                0.0s
 => [internal] load metadata for docker.io/library/python:3.14-sli  2.7s
 => [internal] load .dockerignore                                   0.0s
 => => transferring context: 108B                                   0.0s
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:f184ac058  3.2s
 => => resolve docker.io/library/python:3.14-slim@sha256:f184ac058  0.0s
 => => sha256:0ae2d03beb7340f68a2bd1df5aa2fe05ab966f74 250B / 250B  0.3s
 => => sha256:6cb7ad5146588cc35e78489f7641af38d2 12.54MB / 12.54MB  1.3s
 => => sha256:c7c16d3ef33b3cb0c930934eafb896736e93 1.23MB / 1.23MB  1.5s
 => => sha256:9ecb652be573c707bd41b8b97f2597c2ed 30.28MB / 30.28MB  2.4s
 => => extracting sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca  0.4s
 => => extracting sha256:c7c16d3ef33b3cb0c930934eafb896736e93e7723  0.0s
 => => extracting sha256:6cb7ad5146588cc35e78489f7641af38d204793f0  0.2s
 => => extracting sha256:0ae2d03beb7340f68a2bd1df5aa2fe05ab966f74e  0.0s
 => [internal] load build context                                   0.0s
 => => transferring context: 2.61kB                                 0.0s
 => [2/5] WORKDIR /app                                              0.2s
 => [3/5] COPY requirements.txt .                                   0.0s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt       11.2s
 => [5/5] COPY server.py tools.py schedule.json ./                  0.0s
 => exporting to image                                              1.8s
 => => exporting layers                                             0.9s
 => => exporting manifest sha256:916f018e0099323372f8653bfb185edcb  0.0s
 => => exporting config sha256:373e83191a1b442b57addaa0b30cd3ee9e1  0.0s
 => => exporting attestation manifest sha256:6417e5d77db63879d4da9  0.0s
 => => exporting manifest list sha256:ddf64232d9086dcec087e20fbaa2  0.0s
 => => naming to docker.io/library/ipr5-mcp:latest                  0.0s
 => => unpacking to docker.io/library/ipr5-mcp:latest   

команда запуска для контейнера
docker run -d --name ipr5-mcp -p 127.0.0.1:8000:8000 ipr5-mcp

внутри контейнера сервер идет по 0.0.0.0:8000
на ноутбуке доступ к порту через 127.0.0.1:8000

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:


вывод команды docker ps после команды запуска
    CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS          PORTS                      NAMES
    5069ca065cc1   ipr5-mcp   "python server.py --…"   10 minutes ago   Up 10 minutes   127.0.0.1:8000->8000/tcp   ipr5-mcp

команда проверки доступен ли сервер

curl -i http://127.0.0.1:8000/healthz

вывод

    HTTP/1.1 200 OK
    date: Sun, 20 Dec 2026 12:55:36 GMT
    server: uvicorn
    content-length: 15
    content-type: application/json

    {"status":"ok"}%

инициализация
curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d @initialize.json

вывод
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:13:20 GMT
server: uvicorn
content-type: application/json
content-length: 275

    {"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

уведомление готовность

curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d @initialized.json

вывод

HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 12:13:35 GMT
server: uvicorn
content-type: application/json
content-length: 0

инструменты 

curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d @list.json

вывод

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:13:45 GMT
server: uvicorn
content-type: application/json
content-length: 767

    {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}% 

поиск клуба orbit

curl -i http://127.0.0.1:8000/mcp \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d @orbit.json

вывод

HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:13:50 GMT
server: uvicorn
content-type: application/json
content-length: 135

    {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

сервер в Docker работает, инструменты доступны, поиск клуба orbit выводит Б-204 верно

## 10. Вопрос ассистенту
не делала
- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
