# Нереляционная модель данных
## Графическое представление
![NoSQL Data Model](https://github.com/moevm/nosql2h22-math/blob/main/wiki/images/NoSQL%20Data%20Model.png)

## Описание назначений коллекций, типов данных и сущностей

### Коллекция "Users"

#### Назначение
Хранит в себе данные пользователей (сущности User).

#### Содержание полей:
* `email: String` - адрес электронной почты пользователя (логин);
* `password: String`
* `first_name: String`
* `last_name: String`
* `role: String`
* `tasks: Array<ObjectId>`
* `history: Array<Object>`
  * `timestamp: Date`
  * `action: String`
  * `content: String`

### Коллекция "Classes"

#### Назначение
Содержит в себе данные созданных классов (сущности Class).

#### Содержание полей:
* `title: String`
* `members: Array<ObjectId>`
* `homeworks: Array<ObjectId>`

### Коллекция "Homeworks"

#### Назначение
Содержит информацию о заданных домашних заданиях (сущности Homework).

#### Содержание полей:
* `created_timestamp: Date`
* `deadline_timestamp: Date`
* `tasks: Array<Object>`
  * `categories: Array<String>`
  * `count: Number`

### Коллекция "Tasks"

#### Назначение
Хранит в себе данные сгенерированных задач (сущности Task).

#### Содержание полей:
* `content: String`
* `created_timestamp: Date`
* `categories: Array<String>`
* `correct_answer: Number`
* `attempts: Array<Object>`
  * `start_timestamp: Date`
  * `end_timestamp: Date`
  * `user_answer: Number`
  * `status: String`

### Коллекция "Logs"

#### Назначение
Содержит информацию о системных сообщениях (сущности Log).

#### Содержание полей:
* `timestamp: Date`
* `level: String`
* `content: String`

### Описание типов связей


## Оценка удельного объема информации, хранимой в модели

## Избыточность модели

## Направление роста модели при увеличении количества объектов каждой сущности

## Запросы к модели



