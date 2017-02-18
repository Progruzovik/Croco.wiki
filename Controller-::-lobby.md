Контроллер, отвечающий за взаимодействие с игровой комнатой.

#Виды запросов

## /roles
Роли игроков в комнате.

_Метод:_ **GET**

_Ответ:_
* **painter** – художник: _[Player](/Progruzovik/CrocoAPI/wiki/Object-::-Player)_
* **players** – список игроков, которые отгадывают: [_[Player](/Progruzovik/CrocoAPI/wiki/Object-::-Player)_]

## /game
Получить чат и нарисованное изображение.

_Метод:_ **GET**

_Ответ:_
* **messages** – список сообщений: [_[Message](/Progruzovik/CrocoAPI/wiki/Object-::-Message)_]
* **quads** – список нарисованных пикселей: [_[Quad](/Progruzovik/CrocoAPI/wiki/Object-::-Quad)_]

## /message
Отправить сообщение (сработает только когда игрок угадывает).

_Метод:_ **POST**

_Параметры:_
* **value** – текст сообщения

## /quad
Нарисовать квадрат (сработает только когда игрок рисует).

_Метод:_ **POST**

_Параметры:_
* **number** – номер квадрата
* **color** – цвет квадрата