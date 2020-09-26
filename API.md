# API обмена с сервером приложения Сказочник
## Введение
Приложение Сказочник служит для игры - создания сказки. 
Данное API описывает обмен клиента с сервером. 
Цель:
* Управление данными пользователя
* Управление сказками
* Управление медиаконтентом 

**Правила именования полей:**
Поле начинается с маленькой буквы. Слова отделяются друг от друга заглавной буквой.  

## Пользователи
**Пользователи** - это зарегистрированные в системе игроки. При игре на одном телефоне будет 1 зарегистрированный пользователь, а остальные игроки будут по именам и вне системы. 
При игре на нескольких телефонах в каждом приложении будет 1 свой пользователь. 

### Регистрация в системе: SignUp

**Запрос**  
Post запрос.  
Поля: 
* login : string - уникальный логин пользователя
* pass : string - пароль пользователя
* nickName: string - Имя пользователя, под которым он будет виден себе и другим игрокам в системе (не персонаж)
* email : string - почтовый адрес пользователя (если нужно подтверждение по почте, ну и для рекламы)

```
{
    "nickName": "Ivan",
    "login": "uniqueLogin",
    "pass": "pass",
    "email": "mail@mail.ru"
}
```

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* login : String - логин пользователя из запроса
* id : Long- выданный при регистрации Id пользователя. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* token : String - секретный ключ доступа. Будет использоваться для получения своих данных.
* error : string - описание ошибки в случае, если результат failed. Например, "Пользователь с таким логином уже существует".  

```
{
    "result": "success",
    "login": "uniqueLogin",
    "id": 123456789,
    "token": "231423rafq32r398gfds09dfg83l125",
    "error": ""
}
```

### Логин в системе: Login
Get Запрос.  
Поля: 
* login : String - логин пользователя из запроса 
* pass : string - пароль пользователя  

http://site/api/v1/login?login=uniqueLogin&pass=myPass

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* login : String - логин пользователя из запроса
* nickName: string - Имя пользователя, под которым он будет виден себе и другим игрокам в системе (не персонаж)
* id : Long - выданный при регистрации Id пользователя. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* token : String - секретный ключ доступа. Будет использоваться для получения своих данных.
* error : string - описание ошибки в случае, если результат failed. Например, "Неверное имя пользователя или пароль".  

```
{
    "result": "success",
    "login": "uniqueLogin",
    "nickName": "Ivan",
    "id": 123456789,
    "token": "231423rafq32r398gfds09dfg83l125",
    "error": ""
}
```

### Получение данных пользователя: GetUserData
Можно вернуть только свои данные или данные друзей. 
Get Запрос.  
Поля: 
* userId: Long- выданный при регистрации Id пользователя по которому необходимо получить информацию. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* token : String - секретный ключ доступа. 

http://site/api/v1/getuserdata?userId=12345&token=2341kja9ue3ijadsf

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* nickName: string - Имя пользователя, под которым он будет виден себе и другим игрокам в системе (не персонаж)
* id : Long - выданный при регистрации Id пользователя. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* token : String - секретный ключ доступа. Будет использоваться для получения своих данных.

```
{
    "result": "success",
    "nickName": "Ivan",
    "id": 123456789,
    "token": "231423rafq32r398gfds09dfg83l125",
    "error": ""
}
```

### Получение друзей : GetFriends
Список друзей позволяет получить данные доверенных контактов, с которыми можно поиграть. 
Get Запрос.  
Поля: 
* userId: Long - выданный при регистрации Id пользователя по которому необходимо получить информацию. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* token : String - секретный ключ доступа. 

http://site/api/v1/getFriends?userId=12345&token=2341kja9ue3ijadsf

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* nickName : string - Имя пользователя, под которым он будет виден себе и другим игрокам в системе (не персонаж)
* id : Long - выданный при регистрации Id пользователя. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям

```
{
    "result": "success",
    "error": "",
    {
        "nickName": "Ivan",
        "id": 123456789,
    }
    {
        "nickName": "Petr",
        "id": 1111111,
    }
}
```
## Сказка
### Описание сущностей

* Story - Сказка. Сущность содержащая сказку (ключевой объект игры)
* Location - Локация. Сущность содержащая фон, на котором проходит игра
* Cover - Обложка. Сущность содержащая картинку обложки сказки
* SentenceOfTale - Предложение. Сущность содержащая одно предложение из сказки. Содержит Игрока, Текст предложения и номер хода.
* Player - Игрок. Сущность содержащая игрока. Игроки ходят по очереди. В каждом предложении сохраняется кто его делал.
* Character - Герой. Сущность содержащая героя. Каждый игрок при начале игры выбирает себе героя. Герой имеет имя и аватарку

```
data class Story (
    val id: Long,
    var name: String,
    var authors: String,
    var coverUrl: String,
    var location: Location?,
    var sentences: List<SentenceOfTale>?
)

data class Location(
    val id: Long,
    val name: String,
    val imageUrl: String,
    val imageForRecycler: String,
    val descriptions: String
)

data class Cover(
    val id: Long,
    val name: String,
    val imageUrl: String,
    val imagePreview: String
)

data class SentenceOfTale (
    val id: Long,
    val player: Player?,
    val step: Int,
    val content: String,
    val contentType: ContentTypeEnum
)

data class Player (
    val id: Long,
    val name: String,
    val character: Character?
)

data class Character(
    val id: Long,
    val name: String,
    val avatarUrl: String,
    val avatarUrlSelected: String
)

```



### Получение списка сказок: GetStories

Получить список сказок по Id пользователя  
_(Продумать запрос популярных сказок, сказок на тему и т.п.)_  
_(Продумать запрос ограничения по возрасту)_  
Get Запрос.  
Поля: 
* userId: Long - выданный при регистрации Id пользователя по которому необходимо получить информацию. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям.
* token : String - секретный ключ доступа. 

http://site/api/v1/getStories?userId=12345&token=2341kja9ue3ijadsf

**Ответ**  
Поля: 
* result : string- результат запроса. Значения success/failed
* id : Long - выданный при регистрации Id пользователя. По этому Id можно запрашивать информацию не только по себе, но и по другим пользователям
* name: string- название сказки
* authors: string - список авторов через запятую (для обложки)
* coverUrl: string - ссылка на файл обложки

```
{
    "result": "success",
    "error": "",
    {
        "id": 12345,
        "name": "StoryName",
        "authors": "Ivan, Petr, Sergey",
        "coverUrl": "http://..."
    },
    {
        "id": 88888,
        "name": "StoryName2",
        "authors": "Petr, Galina",
        "coverUrl": "http://..."
    }
}
```


### Получение сказки: GetStory

Получить сказку по ее Id  

Get Запрос.  
Поля: 
* storyId: Long - уникальный идентификатор сказки
* token : String - секретный ключ доступа. (может пригодиться, если не все сказки можно будет получать. Авторские права или приватные сказки, пока не знаю зачем нужно). 

http://site/api/v1/getStory?storyId=12345abcd&token=2341kja9ue3ijadsf

**Ответ**  
_Примечание:_ В процессе разработки сказки добавилась сущность Игрок. Именно она содержит сущность герой.
```
Player (
    id: Long,
    name: String,
    character: Character (Nullable)
)
```

ее необходимо добавить в запросы добавления и запроса сказки!!!

***


Поля: 
* result : string - результат запроса. Значения success/failed
* id : Long - уникальный идентификатор сказки
* name: string - название сказки
* authors: string - список авторов через запятую (для обложки)
* coverUrl: string - ссылка на файл обложки
* location - параметры локации
  * id : Long - уникальный идентификатор локации
  * name: string - имя локации
  * imageUrl : string - адрес fullscreen картинки локации
  * imageForRecycler : string - адрес картинки локации (маленькая, квадратная с закругленными краями)
  * description : string - описание сказки
* SentencesOfTales - список предложений сказки
  * sentence - предложение сказки
    * id : Long - уникальный идентификатор предложения
    * character - Персонаж
      * id : Long - уникальный идентификатор персонажа
      * name : string - имя персонажа
      * avatarUrl - адрес картинки аватара персонажа
    * step: int - шаг в игре (номер предложения в тексте)
    * content : string - содержимое предложения. На первом этапе текст, на втором может быть адрес картинки, звука или видео
    * contentType : string - тип содержимого.   text, picture, sound, video  

```
{
    "result": "success",
    "error": "",
    {
        "id": 12345,
        "name": "StoryName",
        "authors": "Ivan, Petr, Sergey",
        "coverUrl": "http://...",
        "location" : {
            "id" : 1111,
            "name" : "Старый дом",
            "imageUrl" : "http://...",
            "imageForRecycler" : "http://...",
            "description" : "Эта поучительная история..."
        },
        "SentencesOfTales" : {
            "sentence" : {
                "id": 2222,
                "character": {
                    "id" : 5674,
                    "name": "Ведущий",
                    "avatarUrl" : "http://..." 
                },
                "step" : 1,
                "content" : "Жила была жадная девочка...",
                "contentType" : "text"
            },
            "sentence" : {
                "id": 3322
                "character": {
                    "id" : 3456,
                    "name": "Девочка",
                    "avatarUrl" : "http://..." 
                },
                "step" : 2,
                "content" : "И вовсе я не жадная",
                "contentType" : "text"
            },
            ...
        }
    }
}
```

### Получить список локаций GetLocations  

Получить списка локаций

Get Запрос.  
Поля: 
* token : String - секретный ключ доступа. (может пригодиться, для ограничения по возрасту, что бы не показывать детям взрослый контент )

http://site/api/v1/getLocations?token=2341kja9ue3ijadsf

**Ответ**  
Поля: 

* location - параметры локации
  * id : Long - уникальный идентификатор локации
  * name : string - имя персонажа
  * imageUrl : string - адрес fullscreen картинки локации
  * imageForRecycler : string - адрес картинки локации (маленькая, квадратная с закругленными краями)
  * description : string - описание сказки

```
{
    "location" : {
        "id" : 12345,
        "name" : "Старый дом",
        "imageUrl" : "http://...",
        "imageForRecycler" : "http://...",
        "description" : "Заброшенный дом в глухом лесу"
    }
    "location" : {
        "id" : 4534,
        "name" : "Деревня Смурфиков",
        "imageUrl" : "http://...",
        "imageForRecycler" : "http://...",
        "description" : "Страна гномов и эльфов"
    }
    ...
}
```
### Добавить сказку: AddStory

**Запрос**  
Post запрос.  
Поля: 
* name: string - Название сказки
* authors: string - Список авторов (текст через запятую, ни к чему не привязан). При добавлении скорее всего будет пустым.
* coverUrl: string - Url картинки обложки. При добавлении скорее всего будет пустым.
* locationId: Long - id локации. При добавлении скорее всего будет 0.
* userId: Long - id пользователя для, который создает сказку. 
* token : String - секретный ключ доступа.

```
{
    "name": "Страшная сказка",
    "authors": "",
    "coverUrl": "",
    "locationId": 12345,
    "userId": 11111122223333
    "token": "231423rafq32r398gfds09dfg83l125"
}
```

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* id : long - id, выданное сказке. По этому id ее можно будет запросить или обновить. 
* error : string - описание ошибки в случае, если результат failed. Например, "У Вас нет права редактировать эту сказку".  

```
{
    "result": "success",
    "id": 123453333,
    "error": ""
}
```


### Обновить параметры сказки: UpdateStory

**Запрос**  
Post запрос.  
Поля: 
* id: Long - id сказки
* name: string - Название сказки
* authors: string - Список авторов (текст через запятую, ни к чему не привязан)
* coverUrl: string - Url картинки обложки
* locationId: Long - id локации
* userId: Long - id пользователя для проверки права обновлять сказку. 
* token : String - секретный ключ доступа.

```
{
    "id": 12345,
    "name": "Страшная сказка",
    "authors": "Иванов, Петров, Сидоров",
    "coverUrl": "http://...",
    "locationId": 112255,
    "userId": 11111122223333
    "token": "231423rafq32r398gfds09dfg83l125"
}
```

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* id : Long - id сказки
* error : string - описание ошибки в случае, если результат failed. Например, "У Вас нет права редактировать эту сказку".  

```
{
    "result": "success",
    "id": 12345,
    "error": ""
}
```
### Добавить предложение: AddSentence  
**Запрос**  
Post запрос.  
Поля: 
* storyId: Long - id сказки
* characterId: Long - id персонажа
* step: Int - номер предложения (шага) в сказке
* content: String - содержимое предложения (текст, Url картинки, Url другого типа в зависимости от contentType)
* contentType: String - (Text, Image, Sound, Video) Тип содержимого предложения (текст, картинка, звук, видео, ...)
* userId: Long - id пользователя для проверки права обновлять предложение в сказке. 
* token : String - секретный ключ доступа. 

```
{
    "storyId": 54321,
    "characterId": 44556677,
    "step": 2,
    "content": "Жили были старик со старухой.",
    "contentType": "Text"
    "userId" : 12345
    "token": "231423rafq32r398gfds09dfg83l125"
}
```

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* id : Long - Выданное id предложения
* error : string - описание ошибки в случае, если результат failed. Например, "В сказке уже есть шаг 2".  

```
{
    "result": "success",
    "id": 12345,
    "error": ""
}
```

### Обновить данные предложения: UpdateSentence 

**Запрос**  
Post запрос.  
Поля: 
* id: Long - id предложения
* storyId: Long - id сказки
* characterId: Long - id персонажа
* step: Int - номер предложения (шага) в сказке
* content: String - содержимое предложения (текст, Url картинки, Url другого типа в зависимости от contentType)
* contentType: String - (Text, Image, Sound, Video) Тип содержимого предложения (текст, картинка, звук, видео, ...)
* userId: Long - id пользователя для проверки права обновлять предложение в сказке. 
* token : String - секретный ключ доступа. 

```
{
    "id": 111222333,
    "storyId": 54321,
    "characterId": 44556677,
    "step": 2,
    "content": "Жили были старик со старухой.",
    "contentType": "Text"
    "userId" : 12345
    "token": "231423rafq32r398gfds09dfg83l125"
}
```

**Ответ**  
Поля: 
* result : String - результат запроса. Значения success/failed
* id : Long - id предложения
* error : string - описание ошибки в случае, если результат failed. Например, "У Вас нет права редактировать эту сказку".  

```
{
    "result": "success",
    "id": 12345,
    "error": ""
}
```
