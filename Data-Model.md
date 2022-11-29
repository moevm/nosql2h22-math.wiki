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

User и Task имеют тип связи "один ко многим". Задача обязательно принадлежит только одному пользователю, а к пользователю может относиться как ни одной задачи (если он ещё не решал задачи), так и несколько.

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
Пусть $N_{classes}$ - число классов.
В каждом классе: $N_{members} = 15$ участников, $N_{homeworks} = 10$ домашних заданий. У каждого участника: $N_{history} = 20$ действий и $N_{tasks} = 20$ решённых задач, в каждой из которых по $N_{categories_t} = 3$ категории и $N_{attempts} = 2$ попытки. У каждого домашнего задания: $N_{tasks_h} = 3$ пункта, в каждом из которых $N_{categories_h} = 3$ категории. Число системных логов $N_{logs} = 100$.

Чистый объём данных: $V_{clear} = N_{classes} \cdot (30 + N_{members} \cdot ((173 + 258 \cdot N_{history}) + N_{tasks} \cdot (32 + 14 \cdot N_{categories_t} + 31 \cdot N_{attempts})) + N_{homeworks} \cdot (16 + N_{tasks_h} \cdot (14 \cdot N_{categories_h} + 4))) +$

$+ 216 \cdot N_{logs} = 122365 \cdot N_{classes} + 21600$ байт.

Фактический объём данных: $V_{real} = N_{classes} \cdot ((42 + 12 \cdot N_{members} + 12 \cdot N_{homeworks}) + N_{members} \cdot ((185 + 12 \cdot N_{tasks} + 258 \cdot N_{history}) + N_{tasks} \cdot (44 + 14 \cdot N_{categories_t} + 31 \cdot N_{attempts})) +$

$+ N_{homeworks} \cdot (28 + N_{tasks_h} \cdot (14 \cdot N_{categories_h} + 4))) + 228 \cdot N_{logs} = 130177 \cdot N_{classes} + 22800$ байт.

Избыточность: $\frac{V_{real}}{V_{clear}} = \frac{130177 \cdot N_{classes} + 22800}{122365 \cdot N_{classes} + 21600} = 1 + \frac{7812 \cdot N_{classes} + 1200}{122365 \cdot N_{classes} + 21600}$


## Направление роста модели при увеличении количества объектов каждой сущности
В результате анализа модели данных был получен вывод, что направление роста модели - линейное.





## Примеры запросов к модели для выполнения сценариев

### Восстановление задания при авторизации
```javascript
const user_id = ObjectId('637cef8a42b25ba8ee08ece8')
const categories = ['addition', 'division']
const task_ids = (await schema.users.findOne({'_id': user_id}, {'tasks': 1})).tasks
const result = await schema.tasks.findOne({'_id': {$in: task_ids},
                                           'categories': categories,
                                           'attempts.status': 'in progress'})

```
Количество запросов: 2.

Количество коллекций: 2.

### Вставка попытки решения
```javascript
const task_id = ObjectId('637de40e230fffbc9b34414e')
const user_answer = 10
const correct_answer = (await schema.tasks.findOne({'_id': task_id},
                                                   {'_id': 0, 'correct_answer': 1})).correct_answer
const status = user_answer == correct_answer ? 'correct' : 'not correct'
await schema.tasks.updateOne({'_id': task_id},
                             {$set: {"attempts.$[attempt].end_timestamp": Date.now(),
                                     "attempts.$[attempt].status": status,
                                     "attempts.$[attempt].user_answer": user_answer}},
                             {"arrayFilters": [{"attempt.status": 'in progress'}]})
if (status == 'not correct')
    await schema.tasks.updateOne({'_id': task_id},
                                 {$push: {"attempts": {'start_timestamp': Date.now(),
                                                       'status': 'in progress'}}})
```
Количество запросов: 2 или 3 (создание новой попытки со статусом 'in progress', если пользователь ввёл неверный ответ).

Количество коллекций: 1.

### Создание нового задания
```javascript
const class_ids = [ObjectId('637cf20192bec933530fc362'),
                   ObjectId('637cf4044d77a3dc40b1e37b'),
                   ObjectId('637cfef64d77a3dc40b1e3a5')]
const homework = new schema.homeworks({created_timestamp: Date.now(),
                                       deadline_timestamp: Date.parse('2025-11-22T16:30:29.791+00:00'),
                                       tasks: [{categories: ['addittion', 'subtraction'], count: 5},
                                               {categories: ['multiplication'], count: 3},
                                               {categories: ['addittion', 'division'], count: 8}]})
await homework.save()
await schema.classes.updateMany({'_id': {$in: class_ids}}, {$push: {'homeworks': homework._id}})
```
Количество запросов: 2.

Количество коллекций: 2.

### Получение всех учеников класса
```javascript
const class_id = ObjectId('637cf20192bec933530fc362')
const members = (await schema.classes.findOne({'_id': class_id}, {'_id': 0, 'members': 1})).members
const result = await schema.users.find({'_id': {$in: members}, 'role': 'pupil'})
```
Количество запросов: 2.

Количество коллекций: 2.

### Удаление класса
```javascript
const class_id = ObjectId('637d31e9eb3701aff0787c0c')
const homework_ids = (await schema.classes.findOne({'_id': class_id}, {'_id': 0, 'homeworks': 1})).homeworks
if (homework_ids.length > 0){
    const response = (await schema.classes.aggregate([{$unwind: '$homeworks'},
                                                      {$group: {'_id': '$homeworks', 'count': {$sum: 1}}},
                                                      {$match: {"$expr": {"$in": ["$_id", homework_ids]}, "count": 1}},
                                                      {$project: {'_id': 1}} ])).map(obj => obj._id)
    await schema.homeworks.deleteMany({'_id': {$in: response}})
}
await schema.classes.deleteOne({'_id': class_id})
```
Количество запросов: 2 или 4, в зависимости от того, были ли у класса домашние задания (удаление домашних заданий, которые были присвоены только этому классу).

Количество коллекций: 1 или 2 (по причине, описанной в количестве запросов).

### Получение актуального домашнего задания и задач, которые были сделаны в этот промежуток
```javascript
const user_id = ObjectId('637cef8a42b25ba8ee08ece8')
const homework_ids = (await schema.classes.findOne({'members': user_id}, {'_id': 0, 'homeworks': 1})).homeworks
const homework = await schema.homeworks.findOne({'_id': {$in: homework_ids},
                                                 'deadline_timestamp': {$gte: (new Date).toISOString()}},
                                                {'_id': 0})
if (homework != null){
    const task_ids = (await schema.users.findOne({'_id': user_id}, {'_id': 0, 'tasks': 1})).tasks
    const result = await schema.tasks.aggregate([{$match: {'_id': {$in: task_ids}}},
                                                 {$unwind: {'path': '$attempts'}},
                                                 {$match: {'attempts.status': 'correct',
                                                  'attempts.end_timestamp': {$gte: homework.created_timestamp,
                                                                             $lte: homework.deadline_timestamp}}},
                                                 {$project: {'_id': '$_id', 'categories': '$categories'}}])
}
```
Количество запросов: 2 или 4 (в зависимости от того, найдено ли домашнее задание или нет).

Количество коллекций: 2 или 3 (по причине, описанной в количестве запросов).

### Создание нового пользователя (ученик)
```javascript
const user = new schema.users({email: 'mahalichev.n@gmail.com',
                               password: 'mahalichev321',
                               first_name: 'Никита',
                               last_name: 'Махаличев',
                               role: 'pupil'})
await user.save()
```
Количество запросов: 1.

Количество коллекций: 1.

### Создание нового пользователя (учитель)
```javascript
const user = new schema.users({email: 'eyswald@gmail.com',
                               password: 'michail_good_teacher',
                               first_name: 'Михаил',
                               last_name: 'Эйсвальд',
                               role: 'teacher'})
await user.save()

```
Количество запросов: 1.

Количество коллекций: 1.

### Получение пользователя по адресу почты
```javascript
const email = 'mahalichev.n@gmail.com'
const result = await schema.users.findOne({'email': email})
```
Количество запросов: 1.

Количество коллекций: 1.

### Добавление ученика в класс
```javascript
const user_id = ObjectId('637ceff0484241578e5eb04e')
const class_id = ObjectId('637cf20192bec933530fc362')
await schema.classes.updateOne({'members': user_id}, {$pull: {'members': user_id}})
await schema.classes.updateOne({'_id': class_id}, {$push: {'members': user_id}})
```
Количество запросов: 2.

Количество коллекций: 1.

### Получение истории действий пользователя
```javascript
const user_id = ObjectId('637cef8a42b25ba8ee08ece8')
const result = (await schema.users.findOne({'_id': user_id}, {'_id': 0, 'history': 1})).history
```
Количество запросов: 1.

Количество коллекций: 1.

### Получение истории действий всех пользователей
```javascript
const result = await schema.users.find({'history': {$type: 'array', $ne: []}}, {'history': 1})
```
Количество запросов: 1.

Количество коллекций: 1.

### Фильтрация системных логов по уровням логирования
```javascript
const filter = ["DEBUG", "INFO"]
const result = await schema.logs.find({'level': {$in: filter}})
```
Количество запросов: 1.

Количество коллекций: 1.

# Реляционная модель данных
## Графическое представление реляционной модели данных

![scheme-fixed-twice](https://user-images.githubusercontent.com/54897530/204153698-8316ef56-0861-4096-8895-b0b885959b88.png)

## Описание назначений коллекций, типов данных и сущностей
Все связи между таблицами являются необязательными и множественными со стороны, хранящей id главной сущности. Такое обозначение отражает не структуру предметной области, а структуру БД: с точки зрения синтаксиса БД наличие для каждой главной сущности хотя бы одной второстепенной сущности не гарантируется.

### Таблица "User"
Таблица хранит данные зарегистрированного пользователя, которые вводятся при регистрации как ученика, так и учителя:
* `email`: `VARCHAR(30)` ‒ адрес электронной почты пользователя (служит логином);
* `password`: `VARCHAR(30)` ‒ пароль;
* `first_name`: `VARCHAR(25)` ‒ имя пользователя;
* `last_name`: `VARCHAR(25)` ‒ фамилия пользователя.

### Таблица "Pupil"
Таблица хранит ссылки на данные учеников в таблице User и идентификатор класса, в котором состоит ученик. Эти данные вынесены в отдельную таблицу только для "проверки типов": на уровне самой базы данных присутствует защита от добавления пользователя-учителя в класс в качестве пользователя-ученика некорректным запросом; операции только с учениками не требуют дополнительного `WHERE`:
* `FK user_id`: `INT` ‒ id пользователя;
* `FK class_id`: `INT` ‒ id класса.

### Таблица "Teacher"
Таблица хранит ссылку на данные пользователя для каждого учителя. Как и таблица "Pupil", существует только для "проверки типов" и возможности хранения учителей отдельно от учеников:
* `FK user_id`: `INT` ‒ id пользователя.

### Таблица "Class"
Таблица хранит имя класса и ссылку на учителя класса:
* `FK teacher_id`: `INT` ‒ id учителя класса;
* `name`: `VARCHAR(15)` ‒ имя класса.

### Таблица "Homework"
Таблица хранит общие для всего домашнего задания характеристики: дату и время создания, дату и время дедлайна.
* `creation_time`: `DATETIME` ‒ дата и время создания;
* `deadline`: `DATETIME` ‒ дедлайн.

### Таблица "Homework_to_class"
Таблица используется для реализации отношения "многие ко многим" между классами и домашними заданиями (учитель может [задать ДЗ](https://github.com/moevm/nosql2h22-math/wiki/Use-case#%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D1%83%D1%87%D0%B8%D1%82%D0%B5%D0%BB%D0%B5%D0%BC-%D0%B4%D0%BE%D0%BC%D0%B0%D1%88%D0%BD%D0%B5%D0%B3%D0%BE-%D0%B7%D0%B0%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F) нескольким своим классам).
* `FK homework_id`: `INT` ‒ идентификатор домашнего задания;
* `FK class_id`: `INT` ‒ идентификатор класса.

### Таблица "Homework_section"
Таблица хранит данные о разделе ДЗ.
* `count`: `INT` ‒ количество примеров, которые требуется решить в рамках раздела;
* `FK homework_id`: `INT` ‒ идентификатор домашнего задания, к которому относится раздел;
* `addition_enabled`: `BIT` ‒ является ли сложение одной из тем примера;
* `subtraction_enabled`: `BIT` ‒ является ли вычитание одной из тем примера;
* `multiplication_enabled`: `BIT` ‒ является ли умножение одной из тем примера;
* `division_enabled`: `BIT` ‒ является ли деление одной из тем примера.

### Таблица "Task"
Таблица хранит данные о сгенерированном примере.
* `FK pupil_id`: `INT` ‒ идентификатор ученика, в сессию которого был сгенерирован пример. Может быть `NULL`, если пользователь не авторизован;
* `task_text`: `VARCHAR` ‒ текст примера;
* `creation_time`: `DATETIME` ‒ дата и время генерации задания;
* `correct_answer`: `INT` ‒ правильный ответ (всегда является целым числом);
* `addition_enabled`: `BIT` ‒ является ли сложение одной из тем примера;
* `subtraction_enabled`: `BIT` ‒ является ли вычитание одной из тем примера;
* `multiplication_enabled`: `BIT` ‒ является ли умножение одной из тем примера;
* `division_enabled`: `BIT` ‒ является ли деление одной из тем примера;
* `status`: `ENUM("PRG", "PASS", "FAIL")` ‒ текущий статус примера (не решён, решён правильно хотя бы раз, решён неправильно).

### Таблица "Solution"
Таблица хранит данные об отправленном решении.
* `FK task_id`: `INT` ‒ Идентификатор примера, к которому относится решение;
* `submission_time`: `DATETIME` ‒ Дата и время отправки ответа;
* `answer`: `INT` ‒ Ответ ученика;
* `verdict`: `BIT` ‒ Индикатор правильности ответа, чтобы не сравнивать при каждом запросе ответ ученика с эталонным ответом.

### Таблица "Homework_section_to_solution"
Таблица используется для моделирования отношения между решениями и разделами ДЗ ["многие ко многим"](https://github.com/moevm/nosql2h22-math/wiki/Use-case#%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D0%BE%D0%B2-%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%BA%D0%BE%D0%BC).
* `FK solution_id`: `INT` ‒ идентификатор решения;
* `FK section_id`: `INT` ‒ идентификатор раздела домашнего задания.

### Таблица "Log"
Таблица используется для хранения логов.
* `FK user_id`: `INT` ‒ идентификатор пользователя, частью истории действий которого запись является (или `NULL`, если запись не является чатью истории действий)
* `level`: `ENUM("FINEST", "DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL")` ‒ уровень логирования;
* `time`: `DATETIME` ‒ дата и время сообщения;
* `content`: `VARCHAR(100)` ‒ содержание сообщения;
* `action`: `VARCHAR(25)` ‒ вид действия пользователя, если применимо; иначе `NULL`.

## Оценка удельного объема информации, хранимой в модели
### Таблица "User"
* `id` ‒ $4$ байт;
* `email` ‒ $30$ байт;
* `password` ‒ $30$ байт;
* `first_name` ‒ $50$ байт;
* `last_name` ‒ $50$ байт;

Фактический объём на одну запись: $164$ байт.

Чистый объём на одну запись: $160$ байт.

### Таблица "Pupil"
* `id` ‒ $4$ байт;
* `user_id` ‒ $4$ байт;
* `class_id` ‒ $4$ байт;

Фактический объём на одну запись: $12$ байт.

Чистый объём на одну запись: $0$ байт.

### Таблица "Teacher"
* `id` ‒ $4$ байт;
* `user_id` ‒ $4$ байт;

Фактический объём на одну запись: $8$ байт.

Чистый объём на одну запись: $0$ байт.

### Таблица "Class"
* `id` ‒ $4$ байт;
* `teacher_id` ‒ $4$ байт;
* `name` ‒ $30$ байт;

Фактический объём на одну запись: $38$ байт.

Чистый объём на одну запись: $30$ байт.

### Таблица "Homework"
* `id` ‒ $4$ байт;
* `creation_time` ‒ $8$ байт;
* `deadline` ‒ $8$ байт;

Фактический объём на одну запись: $20$ байт.

Чистый объём на одну запись: $16$ байт.

### Таблица "Homework_to_class"
* `id` ‒ $4$ байт;
* `homework_id` ‒ $4$ байт;
* `class_id` ‒ $4$ байт;

Фактический объём на одну запись: $12$ байт.

Чистый объём на одну запись: $0$ байт.

### Таблица "Homework_section"
* `id` ‒ $4$ байт;
* `count` ‒ $4$ байт;
* `homework_id` ‒ $4$ байт;
* `addition_enabled` ‒ $1$ байт;
* `subtraction_enabled` ‒ $1$ байт;
* `multiplication_enabled` ‒ $1$ байт;
* `multiplication_enabled` ‒ $1$ байт;

Фактический объём на одну запись: $16$ байт.

Чистый объём на одну запись: $8$ байт.

### Таблица "Task"
* `id` ‒ $4$ байт;
* `pupil_id` ‒ $4$ байт;
* `task_text` ‒ $20$ байт;
* `creation_time` ‒ $8$ байт;
* `correct_answer` ‒ $4$ байт;
* `addition_enabled` ‒ $1$ байт;
* `subtraction_enabled` ‒ $1$ байт;
* `multiplication_enabled` ‒ $1$ байт;
* `division_enabled` ‒ $1$ байт;
* `status` ‒ $1$ байт;

Фактический объём на одну запись: $45$ байт.

Чистый объём на одну запись: $37$ байт.

### Таблица "Solution"
* `id` ‒ $4$ байт;
* `task_id` ‒ $4$ байт;
* `submission_time` ‒ $8$ байт;
* `answer` ‒ $4$ байт;
* `verdict` ‒ $1$ байт;

Фактический объём на одну запись: $21$ байт.

Чистый объём на одну запись: $12$ байт.

### Таблица "Homework_section_to_solution"
* `id` ‒ $4$ байт;
* `solution_id` ‒ $4$ байт;
* `section_id` ‒ $4$ байт;

Фактический объём на одну запись: $12$ байт.

Чистый объём на одну запись: $0$ байт.

### Таблица "Log"
* `id` ‒ $4$ байт;
* `user_id` ‒ $4$ байт;
* `level` ‒ $1$ байт;
* `time` ‒ $8$ байт;
* `content` ‒ $200$ байт;
* `action` ‒ $50$ байт;

Фактический объём на одну запись: $267$ байт.

Чистый объём на одну запись: $259$ байт.

## Расчёт избыточности модели
Используем обозначения для количества данных каждого типа из аналогичного [пункта](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D0%B8%D0%B7%D0%B1%D1%8B%D1%82%D0%BE%D1%87%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8) для нереляционной БД. Оттуда же возьмём предполагаемые значения переменных. К тому же пусть $N_{teachers}$ ‒ число зарегистрированных в системе учителей, и пусть учителей вчетверо меньше, чем классов.

Фактический объём всей БД равен 
$164 \cdot N_{members} \cdot N_{classes} + 12 \cdot N_{members} \cdot N_{classes} + 8 \cdot N_{teachers} + 38 \cdot N_{classes} + 20 \cdot N_{classes} \cdot N_{homeworks} + 12 \cdot N_{classes} \cdot N_{homeworks} + 16 \cdot N_{classes} \cdot N_{homeworks} \cdot N_{tasks_h} + $
$+ 45 \cdot N_{classes} \cdot N_{members} \cdot N_{tasks} + 21 \cdot N_{classes} \cdot N_{members} \cdot N_{tasks} \cdot N_{attempts} + 12 \cdot N_{classes} \cdot N_{homeworks} \cdot N_{tasks_h} + 267 \cdot N_{history} \cdot N_{members} \cdot n_{classes} + 267 \cdot N_{logs}$ байт. С учётом предполагаемых соотношений переменных размер БД равен $110040 \cdot N_{classes} + 26700$ байт.

Чистый объём БД равен
$160 \cdot N_{members} \cdot N_{classes} + 30 \cdot N_{classes} + 16 \cdot N_{classes} \cdot N_{homeworks} + 8 \cdot N_{classes} \cdot N_{homeworks} \cdot N_{tasks_h} + 37 \cdot N_{classes} \cdot N_{members} \cdot N_{tasks} +$
$+ 12 \cdot N_{classes} \cdot N_{members} \cdot N_{tasks} \cdot N_{attempts} + 259 \cdot N_{history} \cdot N_{members} \cdot n_{classes} + 259 \cdot N_{logs}$ байт. С учётом предполагаемых соотношений переменных размер БД равен $98830 \cdot N_{classes} + 25900$ байт.

Избыточность модели равна $\cfrac{110040 N_{classes} + 26700}{98830 N_{classes} + 25900} = 1 + \cfrac{1121 N_{classes} + 80}{9883 N_{classes} + 2590}$.

## Направление роста модели при увеличении количества объектов каждой сущности
Как можно видеть из выражений размера модели от количества данных, при увеличении количества объектов каждой отдельной сущности размер БД увеличивается линейно.

## Примеры запросов к БД

### Восстановление задания при авторизации (@id = id ученика):
```sql
SELECT task_text FROM Task JOIN Pupil ON Pupil.id = Task.pupil_id WHERE pupil_id = @id AND status = "PRG";
```
Запросы: 1

Задействованные отношения: 2

### Вставка попытки решения:
```sql
INSERT INTO Solution (task_id, answer, verdict)
SELECT task_id FROM Task ORDER BY creation_time DESC LIMIT 1, 42, 1;
```
Запросы: 2

Задействованные отношения: 2

### Создание нового задания (@now – текущее время; @deadline – отметка времени дедлайна):
```sql
INSERT INTO Homework (creation_time, deadline)
VALUES (@now, @deadline);

INSERT INTO Homework_section (homework_id, count, addition_enabled, subtraction_enabled, multiplication_enabled, division_enabled)
SELECT id FROM Homework WHERE creation_time = @now AND deadline = @deadline ORDER BY id DESC LIMIT 1,
20, 0, 1, 1, 0;
```
Запросы: 3

Задействованные отношения: 2

### Получение всех учеников класса (@id = id класса):
```sql
SELECT * FROM User JOIN Pupil ON User.id = Pupil.user_id WHERE class_id = @id;
```
Запросы: 1

Задействованные отношения: 2

### Удаление класса (@id = id класса):
```sql
# Для class_id в Homework_to_class настроен параметр ON DELETE CASCADE;
# Для homework_id в Homework_section настроен параметр ON DELETE CASCADE;

DELETE FROM Class
WHERE id = @id;

DELETE FROM Homework
WHERE id NOT IN
(SELECT DISTINCT Homework.id FROM
Homework JOIN Homework_to_class ON Homework.id = Homework_to_class.homework_id);
```
Запросы: 3

Задействованные отношения: 4

### Получение примеров, решённых во время активности задания (@id = id задания):
```sql
SELECT * FROM Task
    JOIN Solution ON Task.id = Solution.task_id 
    JOIN Homework_section_to_solution ON Homework_section_to_solution.solution_id = Solution.id 
    JOIN Homework_section ON Homework_section_to_solution.section_id = Homework_section.id 
    JOIN Homework ON Homework_section.homework_id = Homework.id
WHERE Homework.id = @id 
    AND DATEDIFF(millisecond, Solution.submission_time, Homework.deadline) < 0 
    AND DATEDIFF(millisecond, Solution.submission_time, Homework.creation_date) > 0 
    AND Solution.verdict = "PASS";
```
Запросы: 1

Задействованные отношения: 5

### Создание нового пользователя (Ученик):
```sql
INSERT INTO User (email, password, first_name, last_name) VALUES ("john.doe@example.com", "2dfd511684ac00b8", "John", "Doe");

INSERT INTO Pupil (user_id)
SELECT id FROM User WHERE email = "john.doe@example.com" AND password = "2dfd511684ac00b8" AND first_name = "John" AND last_name = "Doe" ORDER BY id DESC LIMIT 1;
```
Запросы: 3

Задействованные отношения: 2

### Создание нового пользователя (Учитель):
```sql
INSERT INTO User (email, password, first_name, last_name) VALUES ("john.doe@example.com", "2dfd511684ac00b8", "John", "Doe");

INSERT INTO Teacher (user_id)
SELECT id FROM User WHERE email = "john.doe@example.com" AND password = "2dfd511684ac00b8" AND first_name = "John" AND last_name = "Doe" ORDER BY id DESC LIMIT 1;
```
Запросы: 3

Задействованные отношения: 2

### Получение пользователя по адресу почты (@email – почтовый адрес):
```sql
SELECT * FROM User where email = @email;
```
Запросы: 1

Задействованные отношения: 1

### Добавление ученика в класс (@class – id класса, @pupil – id ученика):
```sql
UPDATE Pupil
SET class_id = @class
WHERE id = @pupil;
```
Запросы: 1

Задействованные отношения: 1

### Получение истории действий пользователя (@id - id пользователя):
```sql
SELECT * FROM Log
WHERE user_id = @id;
```
Запросы: 1

Задействованные отношения: 1

### Получение истории действий всех пользователей:
```sql
SELECT * FROM Log
WHERE user_id IS NOT NULL;
```
Запросы: 1

Задействованные отношения: 1

### Фильтрация системных логов по уровням логирования ("DEBUG", "INFO"):
```sql
SELECT * FROM Log
WHERE user_id IS NULL AND level IN ("DEBUG", "INFO");
```
Запросы: 1

Задействованные отношения: 1

# Сравнение моделей
Размер SQL и NoSQL моделей зависит от объёма входных данных схожим образом ‒ при увеличении количества отдельно взятых сущностей объём базы данных увеличивается линейно. Если допустить рассмотренное [соотношение](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D0%B8%D0%B7%D0%B1%D1%8B%D1%82%D0%BE%D1%87%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8) количества разных сущностей, то:
* Нереляционная база данных занимает $130177 \cdot N_{classes} + 22800$ байт;
* Реляционная база данных занимает $110040 \cdot N_{classes} + 26700$ байт,

где $N_{classes}$ ‒ количество классов. Соответственно, при равном количестве классов и фиксированном отношении прочих сущностей реляционная БД занимает меньше места. При этом избыточность нереляционной БД в тех же условиях меньше.

Для описанных сценариев использования число задействованных при запросе к реляционной БД коллекций не меньше, чем число задействованных коллекций нереляционной БД  для тех же сценариев использования. Реляционная БД также задействует рекордное число коллекций ‒ пять ‒ при реализации сценария "Получение примеров, решённых во время активности задания". 

По количеству необходимых для реализации сценария запросов сложно выделить превосходящую схему: для некоторых сценариев использования количество запросов в реляционную и нереляционную БД одинаково, где-то по этому показателю выигрывает реляционная БД, где-то ‒ нереляционная. Однако нереляционная БД включает дополнительную серверную логику между запросами в некоторых сценариях (яркий пример: `if` в [сценарии удаления класса](https://github.com/moevm/nosql2h22-math/wiki/Data-Model#%D1%83%D0%B4%D0%B0%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%B0).)

Однозначный вывод о превосходстве одной БД над другой сделать сложно: на примерах выше лишь подтверждается классическое соотношение ‒ документо-ориентированные базы данных занимают больше места, но быстрее ищут данные; но даже эти различия выражены не очень ярко. Возможно, в таком случае для выбора схемы хранения данных стоит использовать следующее соображение: если специализированный подход не даёт выраженного преимущества, возможно, стоит использовать универсальный подход. Таким образом, для предполагаемой структуры данных из представленных схем предположительно лучше подойдёт реляционная.