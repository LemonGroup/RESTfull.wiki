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
