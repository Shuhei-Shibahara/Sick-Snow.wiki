# `users`
> 
|   Column Name   | data type | details                   |
|:-----------------:|:---------:|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `email, unique: true`
* index on `session_token, unique: true`
* has_one `shopping session`
* has_many `reviews`
* has_many `favorites`

# `products`

| Column Name | data type | details               |
|:-----------:|:---------:|-----------------------|
| `id`          | bigint    | not null, primary key |
| `name`        | string    | not null              |
| `price`       |  decimal  | not null              |
| `description` | text      | not null              |
| `features`    | boolean   | indexed               |
| `color`       | string    | not null              |
| `size`        | string    | not null              |
| `gender`      | string    | not null              |

* has_many `carts`
* has_many `reviews`
* has_many `favorites`

# `cart_items`

| Column Name | data type | details                        |
|:-----------:|:---------:|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |
| `price`       | decimal   | not null                       |
| `quantity`    | int       | not null                       |
| `color`       | string    | not null                       |
| `size`        | string    | not null                       |

* foreign key `user_id`
* foreign key `product_id`
* belongs_to `user`
* belongs_to `product`

# `reviews`

| Column Name | data type | details                        |
|:-----------:|:---------:|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `user_id`     | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |
| `rating`      | integer   | not null                       |

* foreign key `user_id`
* foreign key `product_id`
* belongs_to `user`
* belongs_to `product`

# `favorites`

| Column Name | data type | details                        |
|:-----------:|:---------:|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, foreign key, indexed |
| `product_id`  | bigint    | not null, foreign key, indexed |

* foreign key `user_id`
* foreign key `product_id`
* belongs_to `user`
* belongs_to `product`