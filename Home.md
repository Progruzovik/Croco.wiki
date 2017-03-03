Каждый **GET**, **POST** или **DELETE** HTTP-запрос к серверу имеет следующий вид:
> .../api/_<контроллер>_/_<запрос>_

* Статус-код ответа: **200** – успех, **304** – данные не изменились с предыдущего запроса (только для запроса .../lobby/game), **400** – неудача
* Ответ (только на GET запросы): строка в формате JSON

### Виды контроллеров:
* [player](/Progruzovik/CrocoAPI/wiki/Controller-::-player)
* [lobby](/Progruzovik/CrocoAPI/wiki/Controller-::-lobby)