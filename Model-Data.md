Модель данных
## Class 
```
Class {
    title     : String,       // Название класса
    students  : [Student],    // Учащиеся, относящиеся к классу         
    teachers  : [Teacher],    // Преподаватели, ответственные за класс
    homeworks : [Task]        // задания, выданные классу для выполнения  
}
```


## Student
```
Student {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
    first_name: String,        // Имя     
    last_name : String,        // Фамилия  
    tasks     : [Task]         // задания, в которых учащийся проявил активность 
}
```


## Task
```
Task {
    info          : String,             // Текст задания  
    solution      : String,             // Эталон решения
    type          : [String],           // Тема задания, к которому относится данная задача
    current_status: String,             // Состояние задания (решено, в процессе, не решено) 
    attempt       : [Attempt]           // Попытки решения
}    

// sub-document
Attempt {
    status : String,   // Резульат решение (правильное, неправильное)    
    text   : String    // Текст попытки решения
}
```

## Teacher 
```
Teacher {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
    first_name: String,        // Имя     
    last_name : String,        // Фамилия  
}
```


## Log 
```
Log {
    role       : String,    // Роль пользователя, чье действие было зафиксировано
    role_id    : ObjectId,  // идентификатор пользователя, чье действие было зафиксировано          
    action     : String,    // Содержание действия     
    log_level  : String,    // уровень логирования (FINEST/DEBUG/INFO/WARNING/ERROR/CRITICAL)
    timestamps : Date       // Временная метка
}
```
## Admin 
```
Admin {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
}
```


