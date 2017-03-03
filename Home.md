Каждый **GET**, **POST** или **DELETE** HTTP-запрос к серверу имеет следующий вид:
> .../api/_<контроллер>_/_<запрос>_

* Статус-код ответа: **200** – успех, **305* – данные не изменеились с предыдущего запроса, **400** – неудача
* Ответ (только на GET запросы): строка в формате JSON

### Виды контроллеров:
* [player](/Progruzovik/CrocoAPI/wiki/Controller-::-player)
* [lobby](/Progruzovik/CrocoAPI/wiki/Controller-::-lobby)