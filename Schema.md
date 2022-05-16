# Postgres Database Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_many servers_owned`
* `has_many user_servers`
* `has_many servers through user_servers`
* `has_many friends`
* `has_many messages_sent`
* `has_many messages_received` for direct messages

## `servers`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null, indexed
`owner_id`        | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `owner_id` references `users`
* index on `owner_id`
* `belongs_to owner`
* `has_many channels`
* `has_many user_servers`
* `has_many users through user_servers`

## `user_servers`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`user_id`            | integer    | not null, indexed, foreign key
`server_id`        | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `user_id` references `users`
* `server_id` references `servers`
* index on `user_id`
* index on `server_id`
* `belongs_to user`
* `belongs_to server`

## `channels`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`server_id`       | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `server_id` references `servers`
* index on `server_id`
* `belongs_to server`
* `has_many messages`
* `has_many users through server`

## `messages`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body`            | text      | not null
`messageable_id`  | integer   | not null, indexed, foreign key
`messageable_type`| string    | not null
`sender_id`       | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `sender_id` references `users`
* index on `sender_id`
* `belongs_to sender`
* `belongs_to messageable`
* `messageable_id` references `channels` or `users`
* `messageable_type` is either `channel` for messages in channels or `user` for direct messages
* index on the combination of `messageable_id` and `messageable_type`

## `friends`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`usera_id`       | integer   | not null, indexed, foreign key
`userb_id`       | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null

* `usera_id` references `users`
* index on `usera_id`
* `userb_id` references `users`
* index on `userb_id`
* `belongs_to usera`
* `belongs_to userb`

### Notes:
friendship exists between user with id A and user with id B if the table contains both

usera_id | userb_id
---------|---------
A        | B
B        | A
---------------------------
friend request pending from user A to user B if 

usera_id | userb_id
---------|---------
A        | B

exists, but 

usera_id | userb_id
---------|---------
B        | A

does not exist