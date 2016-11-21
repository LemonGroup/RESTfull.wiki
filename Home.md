#Спецификация API 

##Разделы для API пользователя
###**1.Авторизация клиента, получение токена **
Запрос:

/user/auth?user=testuser&pass=testpass

Ответ: в ответ добавляется token, ID группы и уровень привилегий 1-обычный пользователь 2-администратор

{"token":"this-is-fake-token","groupId":3,"privilege":2}

## Запрос для работы со справочниками. Все запросы авторизуются добавлением токена в заголовок запроса ##
В заголовок нужно указать
"Content-Type: application/json"
"Auth-Token: здесь_указывается_токен"

Данные передаются в теле запроса в формате json 


Create методы:

Создание персоны
/catalog/persons

JSON:
{"personName":"Путин"}

в ответ возвращается созданный объект с ID
{"id":345,"personName":"Путин"}

Пример теста curl:

curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons



###**2. Общая статистика.** Запрос информации о всех персонах упоминаемых на определённом сайте.

/stat/over_stat?site=<название сайта>
Пример запроса по lenta.ru: /stat/over_stat?site=lenta.ru

Ответ:

[{"person":"Путин","numberOfMentions":100000},{"person":"Медведев","numberOfMentions":50000},{"person":"Навальный","numberOfMentions":25000}]

###**3. Ежедневная статистика.** Запрос информации
 
Формат даты SimpleDateFormat yyyy-MM-dd

/stat/daily_stat?site=<название сайта>&person=<имя персоны (ignorecase)>&start_date=<yyyy-MM-dd>&end_date=<yyyy-MM-dd>

Пример запроса по сайту lenta.ru, персоне Путин, с даты 2014-04-01 по дату 2015-12-01

/stat/daily_stat?site=lenta.ru&person=путин&start_date=2014-04-01&end_date=2015-12-01

Ответ: 
[{"date":"2014-04-01","numberOfNewPages":50},{"date":"2015-12-01","numberOfNewPages":100}]



##Разделы для API администратора

###**3. Справочник "Персоны".**
 * **GET**
 **Запрос:**

 curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/persons

 **Ответ:**
 [{"personName":"Путин"},{"personName":"Медведев"},{"personName":"Навальный"}]

*  **CREATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X POST -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons

 **Ответ:**
 {"personName":"Путин"}

* **UPDATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X PUT -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons/Путин

 **Ответ:**
 {"personName":"Путин"}

* **DELETE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/persons/Путин

 **Ответ:**
 {"personName":"Путин"}

###**4. Справочник "Ключи".**
 * **GET**
 **Запрос:**

 curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/keywords?person=Путин

 **Ответ:**
[{"keyWord":"Путину"},{"keyWord":"Путина"}]

*  **CREATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X POST -d '{"keyWord":"Путиных"}' http://localhost:8080/catalog/keywords/Путин

 **Ответ:**
{"keyWord":"Путиных"}

*  **UPDATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X PUT -d '{"keyWord":"Путиных"}' http://localhost:8080/catalog/keywords/Путин/Путину

 **Ответ:**
{"keyWord":"Путиных"}

*  **DELETE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/keywords/Путин/Путину

 **Ответ:**
{"keyWord":"Путину"}

###**5. Справочник "Сайты".**
 * **GET**
 **Запрос:**

 curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/sites

 **Ответ:**
[{"site":"lenta.ru"},{"site":"rbc.ru"}]

*  **CREATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X POST -d '{"site":"lenta.ru"}' http://localhost:8080/catalog/sites

 **Ответ:**
{"site":"lenta.ru"}

*  **UPDATE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X PUT -d '{"site":"politikus.ru"}' http://localhost:8080/catalog/sites/lenta.ru/

 **Ответ:**
{"site":"politikus.ru"}

*  **DELETE**
 **Запрос:**

 curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/sites/lenta.ru/

 **Ответ:**
{"site":"lenta.ru"}
