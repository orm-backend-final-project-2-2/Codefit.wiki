# Models

## Account

## ExercisesInfo

## Community

## MyHealthInfo

### HealthInfo
```
    HealthInfo {
        int id PK
        int user FK "User_id"
        int age
        float weight
        float height
        date date
    }
```
`User ||--o| HealthInfo : last_health_info`

### Routine
```
    Routine {
        int id PK
        int author FK "User_id"
        str title
        int liked_users FK "User_id"
        int like_count
    }
```
`Routine }|--o| User : author`

`Routine }|--o{ User : liked_users`
