# Нереляционная модель данных
## Графическое представление
![NoSQL Data Model](https://github.com/moevm/nosql2h22-math/blob/main/wiki/images/NoSQL%20Data%20Model.png)

## Описание назначений коллекций, типов данных и сущностей

### Коллекция "Users"

#### Назначение
Хранит в себе данные пользователей (сущности User).

#### Содержание полей
* `email: String` - адрес электронной почты (логин);
* `password: String` - пароль;
* `first_name: String` - имя;
* `last_name: String` - фамилия;
* `role: String` - роль (pupil, teacher, administrator);
* `tasks: Array<ObjectId>` - массив _id [задач](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D0%BA%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%86%D0%B8%D1%8F-tasks), созданных для данного пользователя;
* `history: Array<Object>` - массив сохранённых действий пользователя:
  * `timestamp: Date` - дата действия;
  * `action: String` - класс действия;
  * `content: String` - информация о действии.

### Коллекция "Classes"

#### Назначение
Содержит в себе данные созданных классов (сущности Class).

#### Содержание полей
* `title: String` - название;
* `members: Array<ObjectId>` - массив _id [участников](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D0%BA%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%86%D0%B8%D1%8F-users) класса;
* `homeworks: Array<ObjectId>` - массив _id [домашних заданий](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D0%BA%D0%BE%D0%BB%D0%BB%D0%B5%D0%BA%D1%86%D0%B8%D1%8F-homeworks).

### Коллекция "Homeworks"

#### Назначение
Содержит информацию о заданных домашних заданиях (сущности Homework).

#### Содержание полей
* `created_timestamp: Date` - дата создания;
* `deadline_timestamp: Date` - дедлайн;
* `tasks: Array<Object>` - массив задач, необходимых для выполнения:
  * `categories: Array<String>` - массив категорий задачи (addition, subtraction, multiplication, division);
  * `count: Number` - необходимое количество выполненных задач.

### Коллекция "Tasks"

#### Назначение
Хранит в себе данные сгенерированных задач (сущности Task).

#### Содержание полей
* `content: String` - формулировка задачи;
* `created_timestamp: Date` - дата создания;
* `categories: Array<String>` - массив категорий задачи (addition, subtraction, multiplication, division);
* `correct_answer: Number` - верный ответ на данную задачу;
* `attempts: Array<Object>` - массив попыток решения задачи:
  * `start_timestamp: Date` - дата начала попытки;
  * `end_timestamp: Date` - дата окончания попытки;
  * `user_answer: Number` - введённый ответ;
  * `status: String` - статус попытки (correct, not correct, in progress).

### Коллекция "Logs"

#### Назначение
Содержит информацию о системных сообщениях (сущности Log).

#### Содержание полей
* `timestamp: Date` - дата события;
* `level: String` - уровень логирования (FINEST, DEBUG, INFO, WARNING, ERROR, CRITICAL);
* `content: String` - содержание лога.

### Описание типов связей
User и Class имеют тип связи "многие ко многим". У пользователя может как ни состоять в классе (например, если он только зарегистрировался) или, если пользователь является учителем, состоять в нескольких классах.

User и Task имеют тип связи "один ко многим". Задача обязательно принадлежит только одному пользователю, а к пользователю может относиться как одна задача (если он ещё не решал задачи), так и несколько.

Class и Homework имеют тип связи "многие ко многим". Класс может не иметь домашних заданий (если они ни разу не были заданы), или же иметь несколько. В свою очередь домашнее задание может быть задано одному или нескольким классам сразу.

## Оценка удельного объема информации, хранимой в модели
### Документ User
* `_id`: $12$ байт;
* `email`: $30$ байт;
* `password`: $30$ байт;
* `first_name`: $50$ байт;
* `last_name`: $50$ байт;
* `role`: $13$ байт;
* `tasks`: $12 \cdot N_{tasks}$ &nbsp;байт, где $N_{tasks}$ - количество созданных для данного пользователя задач;
* `history`: $258 \cdot N_{history}$ &nbsp;байт, где $N_{history}$ - количество сохранённых действий пользователя:
  * `timestamp`: $8$ байт;
  * `action`: $50$ байт;
  * `content`: $200$ байт.

Чистый объём документа User: $173 + 258 \cdot N_{history}$ &nbsp;байт.

Фактической объём документа User: $185 + 12 \cdot N_{tasks} + 258 \cdot N_{history}$ &nbsp;байт.

### Документ Class
* `_id`: $12$ байт;
* `title`: $30$ байт;
* `members`: $12 \cdot N_{members}$ &nbsp;байт, где $N_{members}$ - количество участников класса;
* `homeworks`: $12 \cdot N_{homeworks}$ &nbsp;байт, где $N_{homeworks}$ - количество присвоенных домашних заданий.

Чистый объём документа Class: $30$ байт.

Фактической объём документа Class: $42 + 12 \cdot N_{members} + 12 \cdot N_{homeworks}$ &nbsp;байт.

### Документ Homework
* `_id`: $12$ байт;
* `created_timestamp`: $8$ байт;
* `deadline_timestamp`: $8$ байт;
* `tasks`: $(14 \cdot N_{categories_h} + 4) \cdot N_{tasks_h}$ &nbsp;байт, где $N_{tasks_h}$ - количество различных задач:
  * `categories`: $14 \cdot N_{categories_h}$ &nbsp;байт, где $N_{categories_h}$ - количество категорий, использующихся в задаче;
  * `count`: $4$ байта.

Чистый объём документа Homework: $16 + (14 \cdot N_{categories_h} + 4) \cdot N_{tasks_h}$ &nbsp;байт.

Фактической объём документа Homework: $28 + (14 \cdot N_{categories_h} + 4) \cdot N_{tasks_h}$ &nbsp;байт.

### Документ Task
* `_id`: $12$ байт;
* `content`: $20$ байт;
* `created_timestamp`: $8$ байт;
* `categories`: $14 \cdot N_{categories_t}$ &nbsp;байт, где $N_{categories_t}$ - количество категорий, использующихся в задаче;
* `correct_answer`: $4$ байта;
* `attempts`: $31 \cdot N_{attempts}$ &nbsp;байт, где $N_{attempts}$ - количество попыток решения задачи:
  * `start_timestamp`: $8$ байт;
  * `end_timestamp`: $8$ байт;
  * `user_answer`: $4$ байта;
  * `status`: $11$ байт.

Чистый объём документа Task: $32 + 14 \cdot N_{categories_t} + 31 \cdot N_{attempts}$ &nbsp;байт.

Фактической объём документа Task: $44 + 14 \cdot N_{categories_t} + 31 \cdot N_{attempts}$ &nbsp;байт.

### Документ Log
* `_id`: $12$ байт;
* `timestamp`: $8$ байт;
* `level`: $8$ байт;
* `content`: $200$ байт.

Чистый объём документа Log: $216$ байт.

Фактической объём документа Log: $228$ байт.

## Избыточность модели

## Направление роста модели при увеличении количества объектов каждой сущности

## Запросы к модели



