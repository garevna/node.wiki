# :briefcase: Упражнение

Перейдем в песочницу https://glitch.com

В корневой папке создадим файл users.json

###### users.json

~~~json
{
   "garevna" : {
      "name" : "Irina",
      "speciality" : "developer",
      "id": 1
   },
   
   "crash" : {
      "name" : "Valera",
      "speciality" : "librarian",
      "id": 2
   },
   
   "begemot" : {
      "name" : "Ivan",
      "speciality" : "teacher",
      "id": 3
   }
}
~~~

Теперь создадим серверный скрипт **server.js**

Первое, что мы сделаем - это создадим _express_-приложение:

~~~js
const express = require('express');
const app = express();
~~~

Мы собираемся выполнять чтение и запись файла **users.json**

Для этого подключим пакет **fs**

~~~js
const fs = require("fs");
~~~

Теперь настроим _middleware_ для обработки запросов

При записи в файл **users.json** клиент будет присылать данные, которые нужно будет распарсить

Для этого используем пакет **body-parser**:

~~~js
const bodyParser = require ("body-parser");
~~~

Настроим _middleware_ **body-parser** так, чтобы парсить полученные данные как json:

~~~js
app.use( bodyParser.json() );
~~~

Теперь при получении данных ( payload запроса ) от клиента приложение будет использовать _middleware_ **body-parser** для чтения payload как json строки, и возвращать результат как свойство **body** клиентского запроса

Теперь установим заголовки ответа

Мы разрешим все основные операции CRUD ( Access-Control-Allow-Methods ) с любого домена ( Access-Control-Allow-Origin )

Кроме того, мы разрешим использование куки ( Access-Control-Allow-Credentials )  

~~~js
app.use(function (req, res, next) {
    res.setHeader('Access-Control-Allow-Origin', '*');
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, PATCH, DELETE');
    res.setHeader('Access-Control-Allow-Headers', 'X-Requested-With,content-type');
    res.setHeader('Access-Control-Allow-Credentials', true);
    next();
});
~~~

Теперь настроим маршрутизацию

Определим **endpoints**

**endpoint** `/`

при обращении к этому endpoint в ответ наш сервер будет отсылать "Hello"

~~~js
app.get('/', function ( req, res ) {
  res.end( "Hello" );
})
~~~

**endpoint** для получения всех юзеров из базы данных:

~~~js
app.get('/users', function (req, res) {
   fs.readFile( __dirname + "/" + "users.json", 'utf8', function ( err, data ) {
      res.end( data );
   });
})
~~~

И, наконец, **endpoint** для записи нового юзера в базу данных:

~~~js
app.post('/users/:id', bodyParser.json(), function ( req, res ) {
   fs.readFile( __dirname + "/" + "users.json", 'utf8', function ( err, data ) {
      if ( err ) return;
      data = JSON.parse( data );
      Object.assign ( data, { [req.params.id] : req.body } );
      res.end( JSON.stringify(data));
   });
})
~~~

Итак, полный код серверного скрипта:

###### server.js

~~~js
const express = require('express');
const app = express();
const fs = require("fs");
const bodyParser = require ("body-parser")

app.use(bodyParser.json());

app.use(function (req, res, next) {
    res.setHeader('Access-Control-Allow-Origin', '*');
    res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, PATCH, DELETE');
    res.setHeader('Access-Control-Allow-Headers', 'X-Requested-With,content-type');
    res.setHeader('Access-Control-Allow-Credentials', true);
    next();
});

app.get('/', function ( req, res ) {
  res.end( "Hello" );
})

app.get('/users', function (req, res) {
   fs.readFile( __dirname + "/" + "users.json", 'utf8', function ( err, data ) {
      res.end( data );
   });
})

app.post('/users/:id', bodyParser.json(), function ( req, res ) {
   fs.readFile( __dirname + "/" + "users.json", 'utf8', function ( err, data ) {
      if ( err ) return;
      data = JSON.parse( data );
      Object.assign ( data, { [req.params.id] : req.body } );

      res.end( JSON.stringify(data));
   });
})

let port = process.env.port || 3000;

const server = app.listen( port, function () {
   console.log("app listening at ", port)
})
~~~

Теперь из консоли любой вкладки ( можно даже `about:blank` ) можно послать запрос на добавление нового юзера:

~~~js
fetch ("https://json-server-with-router.glitch.me/users/absent", {
    method: "POST",
    headers: {
        "Content-Type" : "application/json"
    },
    body: JSON.stringify ({
        name: "Иван",
        id: 7,
        speciality: "безработный"
    })
})
  .then ( response => response.json() )
    .then ( response => console.log ( response ) )
~~~

Ответ сервера будет таким:

~~~console
Fetch finished loading: OPTIONS "https://json-server-with-router.glitch.me/users/absent"

▼ { garevna: {…}, crash: {…}, begemot: {…}, absent: {…} }
  ► absent: {name: "Иван", id: 7, speciality: "безработный"}
  ► begemot: {name: "Ivan", speciality: "teacher", id: 3}
  ► crash: {name: "Valera", speciality: "librarian", id: 2}
  ► garevna: {name: "Irina", speciality: "developer", id: 1}
  ► __proto__: Object
~~~

Если окрыть вкладку **Network** инструментов разработчика, то можно посмотреть заголовки ответа сервера

Они полностью соответствуют тем, которые мы установили при настройке **middleware**

Можно теперь запросить всех юзеров:

~~~js
fetch ("https://json-server-with-router.glitch.me/users" )
  .then ( response => response.json() )
    .then ( response => console.log ( response ) )
~~~
