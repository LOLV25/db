
# Sistema de Control de Asistencia y Rendimiento Académico

## Diagrama de Base de Datos

```mermaid
erDiagram
    USERS ||--o{ STUDENTS : "puede_ser"
    USERS ||--o{ TEACHERS : "puede_ser"
    USERS ||--o{ ADMINISTRATORS : "puede_ser"
    
    STUDENTS ||--o{ ENROLLMENTS : "tiene"
    STUDENTS ||--o{ ATTENDANCE : "registra"
    STUDENTS ||--o{ GRADES : "obtiene"
    
    TEACHERS ||--o{ COURSES : "imparte"
    TEACHERS ||--o{ ATTENDANCE : "registra"
    TEACHERS ||--o{ GRADES : "asigna"
    
    COURSES ||--o{ ENROLLMENTS : "tiene"
    COURSES ||--o{ ATTENDANCE : "tiene_registros"
    COURSES ||--o{ GRADES : "tiene_calificaciones"
    COURSES }o--|| PERIODS : "pertenece_a"
    
    ADMINISTRATORS ||--o{ REPORTS : "genera"
    
    USERS {
        int id PK
        string email UK
        string password
        enum role
        boolean active
        datetime created_at
        datetime updated_at
    }
    
    STUDENTS {
        int id PK
        int user_id FK
        string student_code UK
        string first_name
        string last_name
        string dni UK
        date birth_date
        string phone
        string address
        datetime created_at
    }
    
    TEACHERS {
        int id PK
        int user_id FK
        string teacher_code UK
        string first_name
        string last_name
        string dni UK
        string phone
        string specialty
        datetime created_at
    }
    
    ADMINISTRATORS {
        int id PK
        int user_id FK
        string admin_code UK
        string first_name
        string last_name
        string dni UK
        string phone
        datetime created_at
    }
    
    COURSES {
        int id PK
        string course_code UK
        string name
        string description
        int teacher_id FK
        int period_id FK
        int credits
        string schedule
        boolean active
        datetime created_at
        datetime updated_at
    }
    
    PERIODS {
        int id PK
        string name
        date start_date
        date end_date
        boolean active
        datetime created_at
    }
    
    ENROLLMENTS {
        int id PK
        int student_id FK
        int course_id FK
        date enrollment_date
        enum status
        datetime created_at
    }
    
    ATTENDANCE {
        int id PK
        int student_id FK
        int course_id FK
        int teacher_id FK
        date attendance_date
        time attendance_time
        enum status
        string notes
        datetime created_at
    }
    
    GRADES {
        int id PK
        int student_id FK
        int course_id FK
        int teacher_id FK
        enum evaluation_type
        decimal grade
        decimal max_grade
        date evaluation_date
        string comments
        datetime created_at
        datetime updated_at
    }
    
    REPORTS {
        int id PK
        int admin_id FK
        enum report_type
        string title
        json parameters
        datetime generated_at
        string file_path
    }
```
