Каждый **GET**, **POST** или **DELETE** HTTP-запрос к серверу имеет следующий вид:
> .../api/_<контроллер>_/_<запрос>_

* Статус-код ответа: **200** – успех, **400** – неудача, **500** – сбой в работе сервера
* Ответ (только на GET запросы): строка в формате JSON

### Виды контроллеров:
* [player](/Progruzovik/CrocoAPI/wiki/Controller-::-player)
* [lobby](/Progruzovik/CrocoAPI/wiki/Controller-::-lobby)