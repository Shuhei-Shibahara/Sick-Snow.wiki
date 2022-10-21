# `Users`
> 
|   Column Name   | data type | details                   |
|:---------------:|:---------:|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `email, unique: true`
* index on `session_token, unique: true`