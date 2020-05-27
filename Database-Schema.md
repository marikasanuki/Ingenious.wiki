## Users Table
| Column Name    | Data Type     | Details |
| -------------  |---------------| ------- |
| id             | integer       | not null, primary key
| username       | string        | not null, indexed, unique
| password_digest| string        | not null
| session_token  | string        | not null, indexed, unique
| created_at     | datetime      | not null
| updated_at     | datetime      | not null

## Tracks Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| title         | string        | not null
| artist        | string        | not null
| album         | string        | not null
| lyrics        | text          | not null
| created_at    | datetime      | not null
| updated_at    | datetime      | not null

## Annotations Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| annotation    | text          | not null
| author_id     | string        | not null, indexed, foreign_key
| track_id      | string        | not null, indexed, foreign_key
| created_at    | datetime      | not null
| updated_at    | datetime      | not null
* author_id references users
* track_id references tracks

## Upvotes Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| upvote_value  | integer       | not null
| author_id     | string        | not null, indexed, foreign_key
| annotation_id | string        | not null, indexed, foreign_key
| upvotable_id  | integer       | not null
| upvotable_type| integer       | not null
| created_at    | datetime      | not null
| updated_at    | datetime      | not null
* author_id references users
* annotation_id references annotations

## Comments Table
| Column Name   | Data Type     | Details |
| ------------- |---------------| ------- |
| id            | integer       | not null, primary key
| comment       | text          | not null
| author_id     | string        | not null, indexed, foreign_key
| track_id      | string        | not null, indexed, foreign_key
| created_at    | datetime      | not null
| updated_at    | datetime      | not null
* author_id references users
* track_id references tracks
