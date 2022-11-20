Модель данных
## Class 
```
Class {
    _id       : ObjectId, 
    title     : String,      // Название класса
    students  : [User],      // Учащиеся, относящиеся к классу         
    teachers  : User,        // Преподаватель, ответственные за класс
    homeworks : [Homeworks]  // задания, выданные классу для выполнения  
}

// sub-document
Homeworks {
   _id      : ObjectId,
   issue    : [Issue],       // Задания по типам 
   deadline : Date           // Срок задания
} 

// sub-document
Issue {
    _id      : ObjectId,     
    type     : [String],    // Тип задания (сложение, сложение и умножение)    
    count    : int          // Колличество заданий данного типа
    _id_task : [ObjectId]   // Идентификатор всех решений учеников #для для реализации статистики
 }
```

## User
```
User {
    _id         : ObjectId, 
    mail        : String,                 // почта = идентификатор пользователя при входе
    password    : String,                 // Хеш-пароля         
    first_name  : String,                 // Имя     
    last_name   : String,                 // Фамилия  
    role        : String,                 // Роль пользователя
    task        : [Task],                 // задания, в которых учащийся проявил активность 
    action_story: [Action_story],         // записями о событиях пользователя
    classes     : [ObjectId]              // К каким классам принадлежит ученик/преподаатель
}

```
## Task
```
Task {   
    _id           : ObjectId, 
    _id_issue     : ObjectId            // Идентификатор темы (подпункт homework)
    info          : String,             // Текст задания  
    solution      : String,             // Эталон решения
    type          : [String],           // Тема задания, к которому относится данная задача
    current_status: String,             // Состояние задания (решено, в процессе, не решено) 
    attempt       : [Attempt]           // Попытки решения
}    

// sub-document
Attempt {
    _id    : ObjectId,     
    status : String,     // Резульат решение (правильное, неправильное)    
    text   : String      // Текст попытки решения
}
```

## Log 
```
Action_story {
    _id        : ObjectId 
    role       : String,    // Роль пользователя, чье действие было зафиксировано
    role_id    : ObjectId,  // идентификатор пользователя, чье действие было зафиксировано          
    action     : String,    // Содержание действия     
    log_level  : String,    // уровень логирования (FINEST/DEBUG/INFO/WARNING/ERROR/CRITICAL)
    timestamp  : Date       // Временная метка
}
```



