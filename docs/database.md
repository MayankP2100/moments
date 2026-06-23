# Database Schema

```mermaid
erDiagram
    USERS ||--o{ MOMENTS : creates
    USERS {
        int id PK
        string name
        string username UK
        string email
        string password
        timestamp created_at
    }
    MOMENTS {
        int id PK
        int user_id FK
        text content
        timestamp created_at
    }
```
