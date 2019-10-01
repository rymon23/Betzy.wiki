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


## **products**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| image_url   | string    | not null                       |
| description | text      | not null                       |
| price       | decimal   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* author_id references users
* index on author_id
* image_url points to image of item


## **reviews**
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| user_id      | integer   | not null, indexed, foreign key |
| product_id   | integer   | not null, indexed, foreign key |
| stars        | integer   | not null                       |
| body         | text      |                                |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* user_id references user
* product_id references product
* stars must be between 1 and 5
* body can be blank
* index on [:user_id , :product_id], unique: true

## carts
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* new instance created with new session
* has_many :line_items
* has_many :products, through: line_items

## line_items
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| quantity    | integer   | not null              |
| product_id  | integer   |                       |
| order_id    | integer   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* bridges products and carts
* allows for different quantities of products in a cart
* belongs_to :carts
* belongs_to :products
