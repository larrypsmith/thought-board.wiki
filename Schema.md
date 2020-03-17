# **Database Schema**

## `users`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| username    | string    | required              |
| email       | string    | required              |

## `boards`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| owner       | integer   | foreign key           |
| title       | string    | required              |
| date        | date      |                       |

`owner` refers to `users`

## `images`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | required, primary key |
| board       | integer   | foreign key           |
| title       | string    | required              |
| caption     | string    | required              |
| url         | string    | required              |
| date        | date      |                       |

`board` refers to `boards`