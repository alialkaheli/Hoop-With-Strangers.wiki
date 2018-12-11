## `users`
column name    | data type    |   details
---------------|--------------|----------------------------
`id`             | integer     | not null, primary key
`fname`          | string      | not null, indexed, unique
`email`          | string      | not null, indexed
`password_digest`| string      | not null
`session_token`  | string      | not null, indexed, unique
`city_name`      | string      | not null, indexed
`created_at`     | datetime    | not null
`updated_at`     | datetime     | not null


## `cities`
column name    | data type    |   details
---------------|--------------|----------------------------
`id`             | integer     | not null, primary key
`name`           | string      | not null, indexed
`created_at`     | datetime    | not null
`updated_at`     | datetime     | not null

## `Events` 
column name    | data type    |   details
---------------|--------------|----------------------------
`id`             | integer     | not null, primary key
`date`          | string      | not null
`time`          | string      | not null
`address`       | string      | not null
`description`  | string      | not null
`user_id`      | integer      | not null, indexed, foreign key(user table)
`city_id`      | integer      | not null, indexed, foreign key(cities table)
`created_at`     | datetime    | not null
`updated_at`     | datetime     | not null

## Reservations 
column name    | data type    |   details
---------------|--------------|----------------------------
`id`             | integer     | not null, primary key
`event_id`      | string      | not null, indexed, foreign key(events table)
`user_id`       | string      | not null, indexed, foreign key(users table)
`created_at`     | datetime    | not null
`updated_at`     | datetime     | not null