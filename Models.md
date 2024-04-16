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
