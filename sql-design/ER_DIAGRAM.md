# Comic Forum ER Diagram

This diagram reflects the schema in [`comic_forum_dump.sql`](../comic_forum_dump.sql). Lines show foreign-key relationships declared by that schema.

```mermaid
erDiagram
    USER {
        BIGINT user_id PK
        VARCHAR username
        VARCHAR nickname
        VARCHAR password
        VARCHAR enabled
        VARCHAR email
        VARCHAR userface
        VARCHAR depiction
    }

    CLASSIFY {
        INT classify_id PK
        VARCHAR title
        VARCHAR description
    }

    FORUM {
        INT forum_id PK
        VARCHAR title
        VARCHAR content
        INT classify_id FK
        BIGINT user_id FK
        INT collects
        INT likes
        TIMESTAMP create_time
    }

    COMMENT {
        INT comment_id PK
        VARCHAR content
        BIGINT user_id FK
        INT forum_id FK
        INT root_comment_id
        INT to_comment_id
        TIMESTAMP time
    }

    BOARD {
        INT board_id PK
        VARCHAR content
        TIMESTAMP board_time
    }

    LIKES {
        INT id PK
        BIGINT user_id FK
        INT forum_id FK
    }

    COLLECTS {
        INT id PK
        BIGINT user_id FK
        INT forum_id FK
    }

    USER ||--o{ FORUM : creates
    CLASSIFY ||--o{ FORUM : categorizes
    USER ||--o{ COMMENT : writes
    FORUM ||--o{ COMMENT : receives
    USER ||--o{ LIKES : makes
    FORUM ||--o{ LIKES : gets
    USER ||--o{ COLLECTS : saves
    FORUM ||--o{ COLLECTS : is_saved_in
```

`COMMENT.root_comment_id` and `COMMENT.to_comment_id` represent reply threading, using `0` for an empty target; the schema does not declare them as foreign keys. `BOARD` is standalone. The `LIKES` and `COLLECTS` tables do not declare a unique constraint on `(user_id, forum_id)`.
