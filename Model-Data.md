Модель данных


## Student
```
Student {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
    first_name: String,        // Имя     
    last_name : String,        // Фамилия  
    class     : [ObjectId],    // Классы, в которые входит учащийся
    task      : [ObjectId]     // задания, в которых учащийся проявил активность 
}
```


## Task
```
Task {
    info          : String,             // Текст задания  
    solution      : String,             // Эталон решения
    type          : [String],           // Тема задания, к которому относится данная задача
    current_status: String,             // Состояние задания (решено, в процессе, не решено) 
    attempt       : [object Attempt]    // Попытки решения
}    

// sub-document
Attempt {
    status : String,   // Резульат решение (правильное, неправильное)    
    text   : String    // Текст попытки решения
}
```

## Teacher 
```
Student {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
    first_name: String,        // Имя     
    last_name : String,        // Фамилия  
    class     : [ObjectId]     // Классы, за которые отвечает преподаватель
}
```

## Class 
```
Class {
    title     : String,        // Название класса
    students  : [ObjectId],    // Учащиеся, относящиеся к классу         
    teachers  : [ObjectId],    // Преподаватели, ответственные за класс
    homeworks : [ObjectId],    // задания, заданные классы для выполнения  
}
```



## Log 
```
Log {
    role       : String,    // Роль пользователя, чье действие было зафиксированно
    role_id    : ObjectId,  // идентификатор пользователя, чье действие было зафиксировано          
    action     : String,    // Содержание действия     
    log_level  : String,    // уровень логирования (FINEST/DEBUG/INFO/WARNING/ERROR/CRITICAL)
    timestamps : Date,      // Временная метка
}
```
## Admin 
```
Admin {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
}
```





