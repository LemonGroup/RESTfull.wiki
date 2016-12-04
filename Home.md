#Спецификация API 

###1. Начало работы. Получение аккаунта.

###1.1.  Регистрация пользователя.

 Перед регистрацией нового пользователя необходимо сделать проверку того, что имя пользователя и email не заняты. Email необходим для восстановления забытого пароля, новый пароль будет выслан на указанный пользователем email.

 Запрос проверки имени пользователя.

 /user/reguser/check_user?username=egor

 Если имя пользователя свободно в ответе сервера установлен http статус 200 - OK, и напротив если пользователь занят в ответе будет статус 409 - Conflict. 
  
 Пример теста: curl -X POST -I http://localhost:8080/user/reguser/check_user?username=egor

 Запрос проверки email пользователя.

 /user/reguser/check_email?email=foo@me.com

 Ответы сервера аналогичны проверке имени пользователя.

 Пример теста: curl -X POST -I http://localhost:8080/user/reguser/check_email?email=foo@me.com

 Регистрация нового пользователя
 curl -H "Content-Type: application/json" -X POST -d '{"username":"vasily","password":"qwerty","email":"vasiliy@me.com"}'       http://localhost:8080/user/reguser.

 В теле запроса передаётся json с данными пользователя.

 В ответ возвращается json c id созданного пользователя и уровнем привилегий, в ответе не передаётся пароль

 {"id":9,"username":"vasily","email":"vasiliy@me.com","privilege":2} 

  ****##Уровни привилегий.

 Параметр privilege в теле json указывает на уровень доступа пользователя и имеет константные значения: 1 - обычный пользователь, доступны функции просмотра общей и ежедневной статистики, изменение своего пароля и email; 2 - администратор группы, имеет право редактировать все справочники, создавать удалять пользователей в своей группе и деалть простых пользователей администраторами и наоборот. 

  ****##Сущность "Группа".

 При регистрации нового пользователя автоматически создаётся группа имя которой совпадает с именем пользователя. Группа используется для разделения экземпляров статистики одних пользователей от статистики других пользователей. К примеру одному пользователю нужна статистика упоминаний Путина на сайте rbc.ru, другому нужна статистика упоминаний Навального на сайте ria.ru. Обе эти статистики полностью изолированы, первый пользователь не будет видеть статистику второго пользователя. Сущность группа существует только на сервере, приложениям не передаётся. 
 Когда пользователь регистрируется он становиться администратором своей группы. В последствии администратор может создавать новых пользователей в своей группе, пользователи могут так же быть администраторами в этой группе или иметь ограниченные права.

###1.2. Авторизация клиента, получение токена 

 Приложение авторизуется при помощи логина и пароля только в первый раз своего обращения к серверу.
В пара логин/пароль проверяются на сервере и в случае успешной авторизации сервер высылает приложению уникальный token, который сохраняется в shared preference приложения. При последующем взаимодействии приложения с сервером, не нужно передавать логин/пароль, достаточно передавать свой token в заголовке запроса.


 Запрос авторизации:

 /user/auth?user=testuser&pass=testpass

 Ответ: в ответ передаётся token. 

 {"token":"this-is-fake-token"}

 Каждый раз при авторизации пользователя методом auth на сервере генерируется новый токен, но прежний токен при этом не   удаляется, это сделано для возможности иметь множество токенов одному пользователю и возможность серверу отличать приложения с которых обратился пользователь. Например мобильная версия авторизуется одним токеном, декстоп приложение другим. Таким образом приложение должно использовать авторизацию логином/паролем только в том случае если в shared  preference отсутствует токен. 

 Последующие запросы авторизуются исключительно токеном, при его отсутствии будет возвращаться http статус UNAUTHORIZED

 В формат передачи токена в заголовке:

 "Auth-Token: здесь_указывается_токен"

------------

###2. Управление учётными записями пользователей.

 * **GET. Запрос всех пользователей**

 Запрос:

 /catalog/accounts
 
 Пример ответа:

 [{"id":5,"username":"anton","email":null,"privilege":1},{"id":6,"username":"muslim","email":null,"privilege":2}]

 Пример теста: curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X GET   http://localhost:8080/catalog/accounts

* **POST. Создание нового пользователя**

 Запрос:

 /catalog/accounts
 
 Пример ответа:

 {"id":8,"username":"egor","email":"anton@me.com","privilege":1}

 Пример теста: curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X POST -d '{"username":"egor","password":"qwerty1","email":"anton@me.com","privilege":1}'   http://localhost:8080/catalog/accounts

* **DELETE. Удаление пользователя**

 Запрос в path variable указывается id пользователя которого нужно удалить:

 /catalog/accounts/{id}
 
 Пример ответа:

 При успешном удалении ответ приходит с http статусом Ok. При отсутствии пользователя, Http статус: NO_CONTENT

 Пример теста: curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/accounts/11

 Запросы редактирования пользователей 

* **PUT. Изменение привилегий**

 Пример использования:

 curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"privilege":2}' http://localhost:8080/catalog/accounts/privilege

* **PUT. Изменение email**

 Пример использования:

 curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"email":"carlson@gmail.com"}' http://localhost:8080/catalog/accounts/email

* **PUT. Изменение пароля**

 Пример использования:

 curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"password":"reewr034k"}' http://localhost:8080/catalog/accounts/password

------------

###**3. Запросы работы со справочниками статистики.**##


 Данные передаются в теле запроса в формате json 

###**3.1. Справочник "Персоны".**

 * **GET. Запрос всех персон**

 **Запрос:**

 /catalog/persons

 **Ответ:**

 [{"id":1,"personName":"Путин"},{"id":2,"personName":"Медведев"},{"id":3,"personName":"Навальный"}]

 Пример теста: 

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/persons                         


 * **POST. Создание персоны:**

 **Запрос:**

 /catalog/persons

 Тело запроса:

 {"personName":"Путин"}

 **Ответ:**

 в ответ возвращается созданный объект с ID

 {"id":345,"personName":"Путин"}

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons


 * **PUT. Изменение персоны:**

 **Запрос:**

 /catalog/persons

 JSON: в теле запроса указывается id персоны и ее новое имя:
 {"id":345,"personName":"Путин"}

 **Ответ:**

 в ответ возвращается измененный объект с ID

 {"id":345,"personName":"Путин"}

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"personName":"Путин"}' http://localhost:8080/catalog/persons

 * **DELETE. Удаление персоны:**

 **Запрос:**

 В URL в качестве path переменной указывается id персоны которую нужно удалить

 /catalog/persons/{id}


 **Ответ:**

 в ответ HTTP.OK. 

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/persons/345

------------

###**3.2. Справочник "Ключевые слова".**

 * **GET. Запрос всех ключевых слов**

 **Запрос:**

 /catalog/keywords

 **Ответ**

 [{"id":1,"personId":1,"keyword":"Путину"},{"id":2,"personId":1,"keyword":"Путина"},  {"id":3,"personId":2,"keyword":"Медведеву"},{"id":4,"personId":2,"keyword":"Медведева"},{"id":5,"personId":3,"keyword":"Навального"},{"id":6,"personId":3,"keyword":"Навальному"}]

 Пример теста: 

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/keywords                         


 * **POST. Создание ключевого слова:**

 **Запрос:**

 /catalog/keywords

 Тело запроса:

 {"personId":3,"keyword":"Путине"}

 **Ответ:**

 в ответ возвращается созданный объект с ID

 {"id":150,"personId":3,"keyword":"Путине"}

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"personId":3,"keyword":"Путине"}' http://localhost:8080/catalog/keywords


 * **PUT. Изменение ключевого слова:**

 **Запрос:**

 /catalog/keywords


 JSON: в теле запроса указывается id ключевого слова и его новое значение:

 {"id":345,"keyword":"Путине"}


 **Ответ**

 в ответ возвращается измененный объект с ID


 {"id":345,"keyword":"Путине"}


 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"keyword":"Путине"}' http://localhost:8080/catalog/keywords

 * **DELETE. Удаление ключевого слова:**

 **Запрос:**

 В URL в качестве path переменной указывается id ключевого слово которое нужно удалить

 /catalog/keywords/{id}


 **Ответ**

 в ответ HTTP.OK. 

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/keywords/345

---------

 ###**3.3. Справочник "Сайты".**

 * **GET. Запрос всех сайтов**

 **Запрос:**

 /catalog/sites

 **Ответ:**

 [{"id":1,"site":"lenta.ru"},{"id":2,"site":"rbc.ru"}]

 Пример теста: 

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/sites                         


 * **POST. Создание сайта:**

 **Запрос:**

 /catalog/sites

 Тело запроса:

 {"site":"lenta.ru"}

 **Ответ**

 в ответ возвращается созданный объект с ID

 {"id":345,"site":"lenta.ru"}

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"site":"lenta.ru"}' http://localhost:8080/catalog/sites


 * **PUT. Изменение сайта:**
 **Запрос:**

 /catalog/sites

 JSON: в теле запроса указывается id сайта и его новое имя:

 {"id":345,"site":"lenta.ru"}

 **Ответ:**

 в ответ возвращается измененный объект с ID

 {"id":345,"site":"lenta.ru"}

 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"site":"lenta.ru"}' http://localhost:8080/catalog/sites

 * **DELETE. Удаление сайта:**

 **Запрос:**

 В URL в качестве path переменной указывается id сайта который нужно удалить

 /catalog/sites/{id}


 **Ответ:**

 в ответ HTTP.OK. 


 Пример теста curl:

 curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/sites/345


 ###**4. Запросы просмотра статистики**
 В заголовке нужно указать:

 "Content-Type: application/json"

 "Auth-Token: здесь_указывается_токен"


 **4.1. Общая статистика.** Запрос информации о всех персонах упоминаемых на определённом сайте.

 /stat/over_stat?siteId=<id сайта>
 Пример запроса по lenta.ru: /stat/over_stat?siteId=323

 **Ответ:**

 [{"person":"Путин","numberOfMentions":100000},{"person":"Медведев","numberOfMentions":50000},{"person":"Навальный","numberOfMentions":25000}]




 **4.2. Ежедневная статистика.** Запрос информации
 
 Формат даты SimpleDateFormat yyyy-MM-dd

 /stat/daily_stat?siteId=<Id сайта>&personId=<Id персоны>&start_date=<yyyy-MM-dd>&end_date=<yyyy-MM-dd>

 Пример запроса по сайту lenta.ru, персоне Путин, с даты 2014-04-01 по дату 2015-12-01

 /stat/daily_stat?siteId=1&personId=2&start_date=2014-04-01&end_date=2015-12-01

Пример теста curl:

curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET 'http://localhost:8080/stat/daily_stat?siteId=1&personId=2&start_date=2014-04-01&end_date=2015-12-01'


 **Ответ:** 
 [{"date":"2014-04-01","numberOfNewPages":50},{"date":"2015-12-01","numberOfNewPages":100}]



