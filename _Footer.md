## Student
Student {
    mail      : String,        // почта = идентификатор пользователя при входе
    password  : String,        // Хеш-пароля         
    first_name: String,        // Имя     
    last_name : String,        // Фамилия  
    class     : [ObjectId],    // Классы, в которые входит учащийся
    task      : [ObjectId],    // задания, в которых учащийся проявил активность 
}
