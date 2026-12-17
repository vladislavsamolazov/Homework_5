Отчёт по ДЗ 5
Я нарешал на 10

4. Готовый инструмент на localhost
Сервер: python server.py --host 127.0.0.1 --port 8000, URL http://127.0.0.1:8000/mcp.
Клиент — Windows PowerShell (Invoke-RestMethod / Invoke-WebRequest, эквивалент curl).
Заголовки: Content-Type: application/json, Accept: application/json, text/event-stream, MCP-Protocol-Version: 2025-11-25.

initialize: моя команда и ответ

Команда:

powershell
Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" -Body '{
  "jsonrpc":"2.0","id":1,"method":"initialize",
  "params":{"protocolVersion":"2025-11-25","capabilities":{},
            "clientInfo":{"name":"ps-client","version":"0.1"}}}'
Ответ:

json
{"jsonrpc":"2.0","id":1,"result":{
  "capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},
  "protocolVersion":"2025-11-25",
  "serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
Сервер вернул protocolVersion: "2025-11-25".

notifications/initialized: моя команда и HTTP-статус

Команда:

powershell
Invoke-WebRequest -Uri $URL -Method Post -Headers $headers -ContentType "application/json" -Body '{
  "jsonrpc":"2.0","method":"notifications/initialized"}'
Ответ: HTTP/1.1 202 Accepted, Content-Length: 0 (тело пустое).

tools/list: моя команда и ответ

Команда:

powershell
$r = Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" `
     -Body '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
$r.result.tools | ConvertTo-Json -Depth 10
Ответ (фрагмент для ping):

json
{
  "name": "ping",
  "description": "Проверить связь с сервером",
  "inputSchema": { "properties": {}, "type": "object", "title": "pingArguments" },
  "outputSchema": {
    "properties": { "result": { "title": "Result", "type": "string" } },
    "required": ["result"], "type": "object", "title": "pingOutput"
  }
}
tools/call: моя команда и ответ

Команда:

powershell
Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" `
  -Body '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
Ответ:

json
{"jsonrpc":"2.0","id":3,"result":{
  "content":[{"text":"pong","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"pong"}}}
На что я посмотрел в inputSchema, чтобы выбрать аргументы:

На inputSchema.properties и отсутствие required: у ping properties — пустой объект {}, поля required нет, поэтому аргументов инструмент не принимает и в tools/call передаётся "arguments": {}. outputSchema при этом описывает результат как объект с обязательным строковым полем result.

6. Поиск аудитории на localhost
В tools.py реализована функция:

python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club.get("club_id") == club_id:
            return club.get("room", "Клуб не найден")
    return "Клуб не найден"
В server.py: from tools import ping, lookup_club_room и регистрация mcp.tool()(lookup_club_room) рядом с ping.

Вывод тестов:

powershell
.venv\Scripts\python.exe -m unittest discover -s tests -v
text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK
Список инструментов после регистрации поиска:

powershell
$r = Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" `
     -Body '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
$r.result.tools | Select-Object name | Format-Table
text
name
----
ping
lookup_club_room
Мои вызовы для orbit и ORBIT и оба результата:

orbit:

powershell
$b1 = '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" -Body $b1 | ConvertTo-Json -Depth 10
json
{"jsonrpc":"2.0","id":4,"result":{
  "content":[{"text":"Б-204","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Б-204"}}}
ORBIT:

powershell
$b2 = '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
Invoke-RestMethod -Uri $URL -Method Post -Headers $headers -ContentType "application/json" -Body $b2 | ConvertTo-Json -Depth 10
json
{"jsonrpc":"2.0","id":5,"result":{
  "content":[{"text":"Клуб не найден","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Клуб не найден"}}}
Оба вызова без ошибки инструмента (isError: false); совпадение по club_id регистрозависимое.

8. Контейнер на ВМ
ВМ: Ubuntu 26.04 LTS, пользователь vmsamolazov, IP 153.51.189.162.
Код и Dockerfile — в ~/starter/starter_upload.
Dockerfile:

dockerfile
FROM python:3.14-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
Мои команды сборки и запуска:

bash
cd ~/starter/starter_upload
docker build -t mcp-server:hw5 .
docker run -d --name mcp-hw5 -p 127.0.0.1:8000:8000 mcp-server:hw5
Вывод одного сеанса на ВМ: docker ps, список инструментов и вызов поиска с результатом:

text
$ docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS        PORTS                      NAMES
de06854ea855   mcp-server:hw5   "python server.py --…"   6 seconds ago   Up 6 seconds  127.0.0.1:8000->8000/tcp   mcp-hw5

$ curl -sS -X POST "$URL" -H "$H1" -H "$H2" -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[
  {"name":"ping","description":"Проверить связь с сервером", ...},
  {"name":"lookup_club_room","description":"Найти аудиторию клуба по точному идентификатору",
   "inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},
                  "required":["club_id"],"type":"object","title":"lookup_club_roomArguments"}, ...}
]}}

$ curl -sS -X POST "$URL" -H "$H1" -H "$H2" -H 'MCP-Protocol-Version: 2025-11-25' \
    --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":3,"result":{
  "content":[{"text":"Б-204","type":"text"}],
  "isError":false,
  "structuredContent":{"result":"Б-204"}}}
Сервер слушает 0.0.0.0:8000 внутри контейнера; порт опубликован только на 127.0.0.1 ВМ.

10. Вопрос ассистенту
Название клиента и способ подключения к серверу на ВМ (без секретов):

Клиент — VS Code + расширение Cline (модель cline:cline-free/nemotron-3.5-super-vl).
MCP-сервер club-server добавлен в настройках Cline: type: streamableHttp, url: http://127.0.0.1:18000/mcp.
Доступ к ВМ — через SSH-туннель:

bash
ssh -i <ключ> -N -L 127.0.0.1:18000:127.0.0.1:8000 vmsamolazov@153.51.189.162
Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

Вопрос без имени функции: «Где встречается клуб с идентификатором orbit?»

Вызванный инструмент: lookup_club_room (на сервере club-server)

Аргументы: {"club_id": "orbit"}

Результат: {"content":[{"type":"text","text":"Б-204"}],"structuredContent":{"result":"Б-204"},"isError":false}

Итоговый ответ ассистента: «Клуб с идентификатором orbit встречается в аудитории Б-204.»