#Спецификация API 

###1. Начало работы. Получение аккаунта.

###1.1.  Регистрация пользователя.

 Перед регистрацией нового пользователя необходимо сделать проверку того, что имя пользователя и email не заняты. Email необходим для восстановления забытого пароля, новый пароль будет выслан на указанный пользователем email.

 Запрос проверки имени пользователя.

 _/user/reguser/check_user?username=egor_

 Если имя пользователя свободно в ответе сервера установлен http статус 200 - OK, и напротив если пользователь занят в ответе будет статус 409 - Conflict. 
  
 Пример теста: _curl -X POST -I http://localhost:8080/user/reguser/check_user?username=egor_

 Запрос проверки email пользователя.

 _/user/reguser/check_email?email=foo@me.com_

 Ответы сервера аналогичны проверке имени пользователя.

 Пример теста: _curl -X POST -I http://localhost:8080/user/reguser/check_email?email=foo@me.com_

 Регистрация нового пользователя:

 _curl -H "Content-Type: application/json" -X POST -d '{"username":"vasily","password":"qwerty","email":"vasiliy@me.com"}'       http://localhost:8080/user/reguser_

 В теле запроса передаётся json с данными пользователя.

 В ответ возвращается json c id созданного пользователя и уровнем привилегий, в ответе не передаётся пароль

 _{"id":9,"username":"vasily","email":"vasiliy@me.com","privilege":2}_ 

   **Уровни привилегий.**

 Параметр privilege в теле json указывает на уровень доступа пользователя и имеет константные значения: 1 - обычный пользователь, доступны функции просмотра общей и ежедневной статистики, изменение своего пароля и email; 2 - администратор группы, имеет право редактировать все справочники, создавать удалять пользователей в своей группе и деалть простых пользователей администраторами и наоборот. 

   **Сущность "Группа".**

 При регистрации нового пользователя автоматически создаётся группа имя которой совпадает с именем пользователя. Группа используется для разделения экземпляров статистики одних пользователей от статистики других пользователей. К примеру одному пользователю нужна статистика упоминаний Путина на сайте rbc.ru, другому нужна статистика упоминаний Навального на сайте ria.ru. Обе эти статистики полностью изолированы, первый пользователь не будет видеть статистику второго пользователя. Сущность группа существует только на сервере, приложениям не передаётся. 
 Когда пользователь регистрируется он становиться администратором своей группы. В последствии администратор может создавать новых пользователей в своей группе, пользователи могут так же быть администраторами в этой группе или иметь ограниченные права.

###1.2. Авторизация клиента, получение токена 

 Приложение авторизуется при помощи логина и пароля только в первый раз своего обращения к серверу.
В пара логин/пароль проверяются на сервере и в случае успешной авторизации сервер высылает приложению уникальный token, который сохраняется в shared preference приложения. При последующем взаимодействии приложения с сервером, не нужно передавать логин/пароль, достаточно передавать свой token в заголовке запроса.


 Запрос авторизации:

 _/user/auth?user=testuser&pass=testpass_

 Ответ: в ответ передаётся token. 

 _{"token":"this-is-fake-token"}_

 Каждый раз при авторизации пользователя методом auth на сервере генерируется новый токен, но прежний токен при этом не   удаляется, это сделано для возможности иметь множество токенов одному пользователю и возможность серверу отличать приложения с которых обратился пользователь. Например мобильная версия авторизуется одним токеном, декстоп приложение другим. Таким образом приложение должно использовать авторизацию логином/паролем только в том случае если в shared  preference отсутствует токен. 

 Последующие запросы авторизуются исключительно токеном, при его отсутствии будет возвращаться http статус UNAUTHORIZED

 В формат передачи токена в заголовке:

 _"Auth-Token: здесь_указывается_токен"_

------------

###2. Управление учётными записями пользователей. 

 * **GET. Запрос всех пользователей**

 Запрос:

 _/catalog/accounts_
 
 Пример ответа:

 _[{"id":5,"username":"anton","email":null,"privilege":1},{"id":6,"username":"muslim","email":null,"privilege":2}]_

 Пример теста: 

 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X GET   http://localhost:8080/catalog/accounts_

 * **GET. Запрос данных своего аккаунта**.

 Запрос:

 _/catalog/accounts/myaccount_
 
 Пример ответа:
 _{"id":10,"username":"testuser","email":"test@mail.ru","privilege":2}_

 Пример теста:
 
 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/accounts/myaccount_

 
_{"id":10,"username":"testuser","email":"d00020@mail.ru","privilege":2}_

* **POST. Создание нового пользователя**

 Запрос:

 _/catalog/accounts_
 
 Пример ответа:

 _{"id":8,"username":"egor","email":"anton@me.com","privilege":1}_

 Пример теста: 
 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X POST -d '{"username":"egor","password":"qwerty1","email":"anton@me.com","privilege":1}'   http://localhost:8080/catalog/accounts_

* **DELETE. Удаление пользователя**

 Запрос в path variable указывается id пользователя которого нужно удалить:

 _/catalog/accounts/{id}_
 
 Пример ответа:

 При успешном удалении ответ приходит с http статусом Ok. При отсутствии пользователя, Http статус: NO_CONTENT

 Пример теста: 

 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/accounts/11_

 Запросы редактирования пользователей 

* **PUT. Изменение привилегий**

 Пример использования:

 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"privilege":2}' http://localhost:8080/catalog/accounts/privilege_

* **PUT. Изменение email**

 Пример использования:

 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"email":"carlson@gmail.com"}' http://localhost:8080/catalog/accounts/email_

* **PUT. Изменение пароля**

 Пример использования:

 _curl -H "Content-Type: application/json; charset: UTF-8" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":10,"password":"reewr034k"}' http://localhost:8080/catalog/accounts/password_

* **PUT. Сброс пароля. Функция "Забыл пароль".**

 Пример использования:

 _curl -H "Content-Type: application/json" -X POST -d '{"email":"твояпочта@*.ru"}' http://localhost:8080/catalog/accounts/reset_password_

 В теле запроса передаётся своя электронная почта. Если такой email есть в базе данных, то пароль привязанный к данному меняется на случайную последовательность символов, новый пароль вместе с именем пользователя электронным письмо передаётся на указанный в запросе email



------------

###**3. Запросы работы со справочниками статистики.**##


 Данные передаются в теле запроса в формате json 

###**3.1. Справочник "Персоны".**

 * **GET. Запрос всех персон**

 **Запрос:**

 _/catalog/persons_

 **Ответ:**

 _[{"id":1,"personName":"Путин"},{"id":2,"personName":"Медведев"},{"id":3,"personName":"Навальный"}]_

 Пример теста: 

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/persons_                         


 * **POST. Создание персоны:**

 **Запрос:**

 _/catalog/persons_

 Тело запроса:

 _{"personName":"Путин"}_

 **Ответ:**

 в ответ возвращается созданный объект с ID

 _{"id":345,"personName":"Путин"}_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"personName":"Путин"}' http://localhost:8080/catalog/persons_


 * **PUT. Изменение персоны:**

 **Запрос:**

 _/catalog/persons_

 JSON: в теле запроса указывается id персоны и ее новое имя:
 _{"id":345,"personName":"Путин"}_

 **Ответ:**

 в ответ возвращается измененный объект с ID

 _{"id":345,"personName":"Путин"}_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"personName":"Путин"}' http://localhost:8080/catalog/persons_

 * **DELETE. Удаление персоны:**

 **Запрос:**

 В URL в качестве path переменной указывается id персоны которую нужно удалить

 _/catalog/persons/{id}_


 **Ответ:**

 в ответ HTTP.OK. 

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/persons/1_

------------

###**3.2. Справочник "Ключевые слова".**

 * **GET. Запрос всех ключевых слов**

 **Запрос:**

 _/catalog/keywords_

 **Ответ**

 _[{"id":1,"personId":1,"keyword":"Путину"},{"id":2,"personId":1,"keyword":"Путина"},  {"id":3,"personId":2,"keyword":"Медведеву"},{"id":4,"personId":2,"keyword":"Медведева"},{"id":5,"personId":3,"keyword":"Навального"},{"id":6,"personId":3,"keyword":"Навальному"}]_

 Пример теста: 

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/keywords_                         


 * **POST. Создание ключевого слова:**

 **Запрос:**

 _/catalog/keywords_

 Тело запроса:

 _{"personId":3,"keyword":"Путине"}_

 **Ответ:**

 в ответ возвращается созданный объект с ID

 _{"id":150,"personId":3,"keyword":"Путине"}_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"personId":3,"keyword":"Путине"}' http://localhost:8080/catalog/keywords_


 * **PUT. Изменение ключевого слова:**

 **Запрос:**

 _/catalog/keywords_


 JSON: в теле запроса указывается id ключевого слова и его новое значение:

 _{"id":345,"keyword":"Путине"}_


 **Ответ**

 в ответ возвращается измененный объект с ID


 _{"id":345,"keyword":"Путине"}_


 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"keyword":"Путине"}' http://localhost:8080/catalog/keywords_

 * **DELETE. Удаление ключевого слова:**

 **Запрос:**

 В URL в качестве path переменной указывается id ключевого слово которое нужно удалить

 _/catalog/keywords/{id}_


 **Ответ**

 в ответ HTTP.OK. 

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/keywords/1)

---------

 ###**3.3. Справочник "Сайты".**

 * **GET. Запрос всех сайтов**

 **Запрос:**

 _/catalog/sites_

 **Ответ:**

 _[{"id":1,"site":"lenta.ru"},{"id":2,"site":"rbc.ru"}]_

 Пример теста: 

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET http://localhost:8080/catalog/sites_                         


 * **POST. Создание сайта:**

 **Запрос:**

 _/catalog/sites_

 Тело запроса:

 _{"site":"lenta.ru"}_

 **Ответ**

 в ответ возвращается созданный объект с ID

 _{"id":345,"site":"lenta.ru"}_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X POST -d '{"site":"lenta.ru"}' http://localhost:8080/catalog/sites_


 * **PUT. Изменение сайта:**
 **Запрос:**

 _/catalog/sites_

 JSON: в теле запроса указывается id сайта и его новое имя:

 _{"id":345,"site":"lenta.ru"}_

 **Ответ:**

 в ответ возвращается измененный объект с ID

 _{"id":345,"site":"lenta.ru"}_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X PUT -d '{"id":345,"site":"lenta.ru"}' http://localhost:8080/catalog/sites_

 * **DELETE. Удаление сайта:**

 **Запрос:**

 В URL в качестве path переменной указывается id сайта который нужно удалить

 _/catalog/sites/{id}_


 **Ответ:**

 в ответ HTTP.OK. 


 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X DELETE http://localhost:8080/catalog/sites/345_


 ###**4. Запросы просмотра статистики**
 В заголовке нужно указать:

 _"Content-Type: application/json"_

 _"Auth-Token: здесь_указывается_токен"_


 **4.1. Общая статистика.** Запрос информации о всех персонах упоминаемых на определённом сайте.

 _/stat/over_stat?siteId=<id сайта>_
 Пример запроса по lenta.ru: /stat/over_stat?siteId=2

 **Ответ:**

 _[{"person":"Путин","numberOfMentions":100000},{"person":"Медведев","numberOfMentions":50000},{"person":"Навальный","numberOfMentions":25000}]_




 **4.2. Ежедневная статистика.** Запрос информации
 
 Формат даты SimpleDateFormat yyyy-MM-dd

 _/stat/daily_stat?siteId=<Id сайта>&personId=<Id персоны>&start_date=<yyyy-MM-dd>&end_date=<yyyy-MM-dd>_

 Пример запроса по сайту lenta.ru, персоне Путин, с даты 2014-04-01 по дату 2015-12-01

 _/stat/daily_stat?siteId=1&personId=2&start_date=2014-04-01&end_date=2015-12-01_

 Пример теста curl:

 _curl -H "Content-Type: application/json" -H "Auth-Token: this-is-fake-token" -X GET 'http://localhost:8080/stat/daily_stat?siteId=1&personId=2&start_date=2014-04-01&end_date=2015-12-01'_


  **Ответ:** 
 _[{"date":"2014-04-01","numberOfNewPages":50},{"date":"2015-12-01","numberOfNewPages":100}]_



