
# **Database Schema**

<a href="https://ibb.co/M8DxHPV"><img src="https://i.ibb.co/wJNFqpW/Union-1.png" alt="Union-1" border="0"></a>


## `users`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | Not Null, Primary Key |
| email           | String     | Not Null              |
| user_name       | String(15) | Not Null              |
| hashed_password | String(15) | Not Null, Unique      |
| created_at      | dateTime   | Not Null              |
| updated_at      | dateTime   | Not Null              |

* unique: `true`

## `usersservers`

| Column Name      | Data Type | Details                       |
|------------------|-----------|-------------------------------|
| user_id          | Integer   | Primary Key                   |
| server_id        | String(15)| Primary Key                   |
| created_at       | dateTime  | Not Null                      |
| updated_at       | dateTime  | Not Null                      |


* `user_id` references `users` table
* `server_id` references `servers` table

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

* `user_id` references `users` table
* `category_id` references `categories` table

## `categories`

| Column Name | Data Type | Details                 |
|-------------|-----------|-------------------------|
| id          | Integer   | Not Null, Primary Key   |
| title       | String(15)| Not Null                |
| created_at  | dateTime  | Not Null                |
| updated_at  | dateTime  | Not Null                |

## `channels`

| Column Name    | Data Type | Details                |
|----------------|-----------|------------------------|
| id             | Integer   | Not Null, Primary Key  |
| title          | String(15)| Not Null               |
| category_id    | Integer   | Not Null, Foreign Key  |
| server_id      | Integer   | Not Null, Foreign Key  |
| created_at     | dateTime  | Not Null               |
| updated_at     | dateTime  | Not Null               |

* `category_id ` references `categories` table
* `server_id ` references `servers` table

## `chats`

| Column Name      | Data Type | Details                |
|---------------|-----------|------------------------|
| id            | Integer   | Not Null, Primary Key  |
| content       | Text      | Not Null               |
| channel_id    | Integer   | Not Null, Foreign Key  |
| created_at    | dateTime  | Not Null               |
| updated_at    | dateTime  | Not Null               |

* `channel_id` references `categories` table

