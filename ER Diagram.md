```mermaid
erDiagram
    USER_DATA {
        int id PK
        string username UNIQUE
        string password
        string first_name
        string surname
        string mobile_number
        string email UNIQUE
        date dob
        string gender
        string profile_picture
        text bio
        string work
        string education
        string location
    }

    POST {
        int id PK
        text content
        datetime created_at
        int user_id FK
    }

    FRIEND {
        int id PK
        int user_id FK
        int friend_id FK
    }

    LIKE {
        int id PK
        int user_id FK
        int post_id FK
    }

    COMMENT {
        int id PK
        text content
        datetime created_at
        int user_id FK
        int post_id FK
    }

    USER_DATA ||--o{ POST : creates
    USER_DATA ||--o{ FRIEND : sends
    USER_DATA ||--o{ FRIEND : receives

    USER_DATA ||--o{ LIKE : likes
    POST ||--o{ LIKE : liked_by

    USER_DATA ||--o{ COMMENT : writes
    POST ||--o{ COMMENT : has
```