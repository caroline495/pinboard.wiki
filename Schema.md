# `users`

|column name      |data type |details                   |
|-----------------|----------|--------------------------|
|`id `            |bigint    |not null, primary key     |
|`username`       |string    |not null, indexed, unique |
|`email`          |string    |not null, indexed, unique |
|`password_digest`|string    |not null                  |
|`session_token`  |string    |not null, indexed, unique |
|`created_at`     |datetime  |not null                  |
|`updated_at`     |datetime  |not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many `:pins`
* has_many `:boards`
* has_many `:follows`
* has_many `:followers`

# `pins`

|column name       |data type |details                        |
|------------------|----------|-------------------------------|
|`id`              |bigint    |not null, primary key          |
|`creator_id`      |bigint    |not null, indexed, foreign key |
|`description`     |string    |not null                       |
|`title`           |string    |not null, indexed              |
|`link`            |string    |not null                       |
|`board_id`        |bigint    |not null, foreign key          |
|`tagged_topics`   |string    |not null,                      |
|`created_at`      |datetime  |not null                       |
|`updated_at`      |datetime  |not null                       |

* `creator_id` references `users`
* index on `creator_id`
* `board_id` references `boards`
* index on `board_id`
* index on `title`
* belongs_to `:creator`
* belongs_to `:board`

# `boards`

|column name       |data type |details                        |
|------------------|----------|-------------------------------|
|`id`              |bigint    |not null, primary key          |
|`creator_id`      |bigint    |not null, indexed, foreign key |
|`description `    |string    |not null                       |
|`name`            |string    |not null, indexed              |
|`private`         |boolean   |not null                       |
|`created_at`      |datetime  |not null                       |
|`updated_at`      |datetime  |not null                       |

* `creator_id` references `users`
* index on `creator_id`
* index on `name`
* belongs_to `:creator`
* has_many `:pins`

# `follows`

|column name       |data type |details                        |
|------------------|----------|-------------------------------|
|`id`              |bigint    |not null, primary key          |
|`user_id`         |bigint    |not null, indexed, foreign key |
|`followed_id`     |bigint    |not null, indexed, foreign key |
|`created_at`      |datetime  |not null                       |
|`updated_at`      |datetime  |not null                       |

* `user_id` references `users`
* index on `user_id`
* `followed_id` references `users`
* index on `[:user_id, :followed_id], unique: true`
* belongs_to `:user`
* belongs_to `:followed`
