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
* has_many :reviews
* has_many :products
* has_one :cart 

## **products**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| description | text      | not null                       |
| price       | decimal   | not null                       |
| store_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* store_id references stores
* index on store_id
* has_many :line_items
* has_many :reviews
* belongs_to :store, foreign_key: store_id

## **stores**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | text      | not null                       |
| owner_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* owner_id references users
* index on owner_id
* has_many :products
* belongs_to :user, foreign_key: owner_id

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
* belongs_to :user, foreign_key: user_id
* belongs_to :product, foreign_key: product_id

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
| cart_id     | integer   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* bridges products and carts
* allows for different quantities of products in a cart
* belongs_to :cart, foreign_key: cart_id
* belongs_to :product, foreign_key: product_id
