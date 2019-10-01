## **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **ratings**
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| item_id      | integer   | not null, indexed, foreign key |
| stars        | integer   | not null                       |
| body         | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* user_id references users
* item_id references items
* stars must be between 1 and 5
* body can be blank
* index on [:user_id , :item_id], unique: true

## **items**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| url         | string    | not null                       |
| body        | text      | not null                       |
| price       | decimal   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id
* url points to image of item

## shopping_cards
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
