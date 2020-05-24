## Users Table
| Column Name    | Data Type     | Details                   |
| -------------  |---------------| -------                   |
| id             | integer       | not null, primary key
| username       | string        | not null, indexed, unique
| password_digest| string        | not null
| session_token  | string        | not null, indexed, unique


## Tracks Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| title         | string        | not null
| artist        | string        | not null
| album         | string        | not null
| lyrics        | text          | not null


## Annotations Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| annotation    | text          | not null
| author_id     | string        | not null, indexed, foreign_key
| track_id      | string        | not null, indexed, foreign_key
* author_id references users
* track_id references tracks

## Likes Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| like          | string        | optional
| author_id     | string        | not null, indexed, foreign_key
| track_id      | string        | not null, indexed, foreign_key
* author_id references users
* track_id references tracks

## Comments Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| comment       | text          | not null
| author_id     | string        | not null, indexed, foreign_key
| track_id      | string        | not null, indexed, foreign_key
* author_id references users
* track_id references tracks
