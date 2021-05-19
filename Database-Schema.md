
# **Database Schema**

<a href="https://ibb.co/VN12www"><img src="https://i.ibb.co/z5MG666/Union.png" alt="Union" border="0"></a><br /><a target='_blank' href='https://the-crosswordsolver.com/maggies-mate-in-the-comics-5-letters'>maggie's hubby in comics crossword</a><br />

## `users`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| email           | String     | Not Null              |
| user_name       | String(15) | Not Null              |
| hashed_password | String(15) | Not Null, Unique      |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |

* unique: true`

## `join_for_users`

| Column Name      | Data Type | Details                       |
|------------------|-----------|-------------------------------|
| id               | Integer   | Not Null, Primary Key         |
| user_id          | Integer   | Not Null, Foreign Key         |
| server_id_unique | String(15)| Not Null, Foreign Key, unique |
| created_at       | dateTime  | Not Null                      |
| updated_at       | dateTime  | Not Null                      |


* `userId` references `users` table
* `server_id_unique references `servers` table

## `join_for_servers`

| Column Name      | Data Type | Details                       |
|------------------|-----------|-------------------------------|
| id               | Integer   | Not Null, Primary Key         |
| user_id_unique   | Integer   | Not Null, Foreign Key, unique |
| server_id        | String(15)| Not Null, Foreign Key         |
| created_at       | dateTime  | Not Null                      |
| updated_at       | dateTime  | Not Null                      |


* `userId` references `users` table
* `server_id_unique references `servers` table

## `servers`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| server_name     | String(15) | Not Null              |
| img_url         | String     | Not Null              |
| user_id         | Integer    | Not Null, Foreign Key |
| category_id     | Integer    | Not Null, Foreign Key |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |

## `categories`

| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | Integer   | Not Null, Primary Key   |
| title       | String(15)| Not Null                |
| created_at  | dateTime  | Not Null                |
| updated_at  | dateTime  | Not Null                |

## `channels`

| Column Name | Data Type | Details                     |
|------------------|-----------|------------------------|
| id               | Integer   | Not Null, Primary Key  |
| title            | String(15)| Not Null               |
| main_contents_id | Integer   | Not Null, Foreign Key  |
| created_at       | dateTime  | Not Null               |
| updated_at       | dateTime  | Not Null               |

## `chats`

| Column Name      | Data Type | Details                |
|---------------|-----------|------------------------|
| id            | Integer   | Not Null, Primary Key  |
| content       | Text      | Not Null               |
| channel_id    | Integer   | Not Null, Foreign Key  |
| created_at    | dateTime  | Not Null               |
| updated_at    | dateTime  | Not Null               |



