# Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many conversations`
+ `has_many messages`

## `workspaces`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | string    | not null, indexed, unique     |
| `users`           | array     |                               |         
| `channels`        | array     |                               |
| `direct_messages` | array     |                               |
| `creator_id`      | bigint    | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`
+ `has_many users`
+ `has_many channels`
+ `belongs_to user`

## `messages`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `content`         | text      | not null, indexed, unique     |
| `author_id`       | bigint    | not null, indexed, foreign key|   
| `conversation_id` | bigint    | not null, indexed, foreign key|        
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `content, unique: true`
+ index on `author_id, unique: true`
+ `belongs_to conversation`
+ `belongs_to user`

## `channels`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | text      | not null, indexed, unique     |
| `creator_id`      | bigint    | not null, indexed, foreign key|    
| `description`     | string    |                               |
| `users`           | array     | not null                      | 
| `messages`        | array     | not null                      |    
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`
+ index on `creator_id, unique: true`
+ `has_many users`
+ `has_many messages`
+ `belongs_to user`

## `conversations`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `messages`        | array     | not null                      |
| `author_id`       | bigint    | not null, indexed, foreign key|    
| `type`            | string    | not null                      |
| `users`           | array     | not null                      |     
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `author_id, unique: true`
+ `has_many messages`
+ `has_many users`
+ `belongs_to user`