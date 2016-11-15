#Спецификация API 

##Разделы

###**1. Общая статистика.** Запрос информации о всех персонах упоминаемых на определённом сайте.

/stat/over_stat?site=<название сайта>
Пример запроса по lenta.ru: /stat/over_stat?site=lenta.ru

Ответ:

[{"person":"Путин","numberOfMentions":100000},{"person":"Медведев","numberOfMentions":50000},{"person":"Навальный","numberOfMentions":25000}]

###**2. Ежедневная статистика.** Запрос информации
 
Формат даты SimpleDateFormat yyyy-MM-dd

/stat/daily_stat?site=<название сайта>&person=<имя персоны (ignorecase)>&start_date=<yyyy-MM-dd>&end_date=<yyyy-MM-dd>

Пример запроса по сайту lenta.ru, персоне Путин, с даты 2014-04-01 по дату 2015-12-01

/stat/daily_stat?site=lenta.ru&person=путин&start_date=2014-04-01&end_date=2015-12-01

Ответ: 
[{"date":"2014-04-01","numberOfNewPages":50},{"date":"2015-12-01","numberOfNewPages":100}]





---------Персоны----------
curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/persons
[{"personName":"Путин"},{"personName":"Медведев"},{"personName":"Навальный"}]
curl -H "Content-Type: application/json" -X POST -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons
{"personName":"Путин"}
curl -H "Content-Type: application/json" -X PUT -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons/Путин
{"personName":"Путин"}
curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/persons/Путин
{"personName":"Путин"}

---------Ключи------------
curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/keywords?person=Путин
[{"keyWord":"Путину"},{"keyWord":"Путина"}]
curl -H "Content-Type: application/json" -X POST -d '{"keyWord":"Путиных"}' http://localhost:8080/catalog/keywords/Путин
{"keyWord":"Путиных"}
curl -H "Content-Type: application/json" -X PUT -d '{"keyWord":"Путиных"}' http://localhost:8080/catalog/keywords/Путин/Путину
{"keyWord":"Путиных"}
curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/keywords/Путин/Путину
{"keyWord":"Путину"}

--------Сайты---------------
curl -H "Content-Type: application/json" -X GET http://localhost:8080/catalog/sites
[{"site":"lenta.ru"},{"site":"rbc.ru"}]
curl -H "Content-Type: application/json" -X POST -d '{"site":"lenta.ru"}' http://localhost:8080/catalog/sites
{"site":"lenta.ru"}
curl -H "Content-Type: application/json" -X PUT -d '{"site":"politikus.ru"}' http://localhost:8080/catalog/sites/lenta.ru/
{"site":"politikus.ru"}
curl -H "Content-Type: application/json" -X DELETE http://localhost:8080/catalog/sites/lenta.ru/
{"site":"lenta.ru"}
