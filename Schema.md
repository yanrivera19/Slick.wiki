# Schema

## `users`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `username`        | string    | not null, indexed, unique     |
| `email`           | string    | not null, indexed, unique     |  
| `workspace_id`    | bigin     | not null, indexed, foreign key|          
| `password_digest` | string    | not null                      |
| `session_token`   | string    | not null, indexed, unique     |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `workspace_id`
+ `workspace_id` references `workspaces`
+ index on `session_token, unique: true`
+ `belongs_to workspaces`
+ `has_many messages`

## `workspaces`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | string    | not null, indexed, unique     |
| `users`           | array     |                               | 
| `creator_id`      | bigint    | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`
+ index on `creator_id`
+ `creator_id` references `users`
+ `has_many users`
+ `has_many channels`
+ `has_many direct_messages`
+ `belongs_to user`

## `messages`
| column name        | data type | details                       |
|:-------------------|:---------:|:------------------------------|
| `id`               | integer   | not null, primary key         |
| `content`          | text      | not null, indexed, unique     |
| `author_id`        | bigint    | not null, indexed, foreign key| 
| `direct_message_id`| bigint    | indexed, foreign key          |    
| `group_message_id` | bigint    | indexed, foreign key          | 
| `channel_id`       | bigint    | indexed, foreign key          |    
| `created_at`       | datetime  | not null                      |
| `updated_at`       | datetime  | not null                      |

+ index on `content, unique: true`
+ index on `author_id`
+ `author_id` references `users`
+ `belongs_to user`
+ `belongs_to direct_message`
+ `belongs_to group_message`
+ `belongs_to channel`

## `direct_messages`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `content`         | text      | not null, indexed, unique     |
| `author_id`       | bigint    | not null, indexed, foreign key|
| `workspace_id`    | bigint    | not null, indexed, foreign key|           
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `content, unique: true`
+ index on `author_id`
+ index on `workspace_id`
+ `author_id` references `users`
+ `workspace_id` references `workspaces`
+ `belongs_to workspace`
+ `has_many messages`
+ `has_many users`

## `group_messages`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `content`         | text      | not null, indexed, unique     |
| `author_id`       | bigint    | not null, indexed, foreign key|   
| `workspace_id`    | bigint    | not null, indexed, foreign key|       
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `content, unique: true`
+ index on `author_id`
+ index on `workspace_id`
+ `author_id` references `users`
+ `workspace_id` references `workspaces`
+ `belongs_to conversation`
+ `belongs_to user`
+ `has_many users`

## `channels`
| column name       | data type | details                       |
|:------------------|:---------:|:------------------------------|
| `id`              | integer   | not null, primary key         |
| `name`            | text      | not null, indexed, unique     |
| `creator_id`      | bigint    | not null, indexed, foreign key|    
| `workspace_id`    | bigint    | not null, indexed, foreign key|  
| `description`     | string    |                               |   
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

+ index on `name, unique: true`
+ index on `creator_id`
+ index on `workspace_id`
+ `creator_id` references `users`
+ `workspace_id` references `workspaces`
+ `has_many users`
+ `has_many messages`
+ `belongs_to user`
+ `belongs_to workspace`