# Schema
**flack** is a slack-like web app intended to improve communication between coworkers and teams.

### Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| display_name    | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### Channels
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| name           | string    | not null                       |
| topic          | string    |                                |
| private?       | boolean   | not null                       |
| admin_id       | integer   | not null, foreign key          |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

### Chat messages
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| body            | string    | not null                       |
| author_id       | integer   | not null, indexed, foreign key |
| messageable_id  | integer   | not null, foreign key, indexed |
| messageable_type| string    | not null,                      |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

```:messageable``` refers to a polymorphic association between messages and either channels or direct messages

### Direct messages
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| name           | string    | not null                       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

## Joins Tables
### Memberships
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, foreign key          |
| memberable_id   | integer   | not null, foreign key, indexed |
| memberable_type | string    | not null,                      |
| channel_id      | integer   | not null, foreign key          |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

```:memberable``` refers to a polymorphic association between memberships and either channels or direct messages
Indexed on [user_id, memberable_id]
