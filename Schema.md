# Schema
**flack** is a slack-like web app intended to improve communication between coworkers and teams.

### Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### Chat messages
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| channel_id  | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Channels
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |
| name           | string    | not null                       |
| direct_message?| boolean   | not null                       |
| admin_id       | integer   | not null, foreign key          |
| workspace_id   | integer   | not null, foreign key, indexed |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

### Workspaces
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| admin_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Joins Tables
### Channel memberships
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, foreign key     |
| channel_id      | integer   | not null, foreign key     |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
Indexed on [user_id, channel_id]

### Workspace memberships
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, foreign key     |
| workspace_id    | integer   | not null, foreign key     |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
Indexed on [user_id, workspace_id]

### Workspace channels
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| channel_id      | integer   | not null, foreign key     |
| workspace_id    | integer   | not null, foreign key     |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
Indexed on [channel_id, workspace_id]