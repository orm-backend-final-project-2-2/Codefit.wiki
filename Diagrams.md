# Diagrams

## Entity-Relationship Diagram

```mermaid
erDiagram
    Users {
        int id PK
        str name UK
        str email UK
        str password
        int health_info_id FK
        datetime created_at
    }

    HealthInfos {
        int id PK
        int user_id FK
        int weight
        int height
        int age
        datetime created_at
    }

    Exercises {
        int id PK
        str difficulty
        str name
        str description
        str video_url
    }

    Routines {
        int id PK
        str routine_name
        int likes
    }

    UsersRoutines {
        int id PK
        int user_id FK
        int routine_id FK
    }

    ExercisesInRoutine {
        int id PK
        int routine_id FK
        int exercise_id FK
        int index
        int sets
        int reps
    }

    WeeklyRoutine {
        int id PK
        int user_id FK
        int day_index
        int routine_id FK
    }

    Posts {
        int id PK
        int user_id FK
        str title
        str content
        int views
        int likes
    }

    Comments {
        int id PK
        int post_id FK
        int user_id FK
        str content
    }

    SubComments {
        int id PK
        int comment_id FK
        int user_id FK
        str content
    }

    Users ||--o{ HealthInfos : has
    Users ||--o{ WeeklyRoutine : plans
    Users ||--o{ Posts : writes
    Users ||--o{ Comments : writes
    Users ||--o{ SubComments : writes
    Users ||--o{ UsersRoutines : has
    UsersRoutines ||--o{ Routines : has
    Routines ||--o{ ExercisesInRoutine : includes
    Exercises ||--o{ ExercisesInRoutine : included_in
    WeeklyRoutine }|--o{ Routines : uses
    Posts ||--o{ Comments : has
    Comments ||--o{ SubComments : has


```