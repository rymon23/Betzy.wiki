## HTML
* **GET** / StaticPagesController#root

## API EndPoints

## users
* **GET**  /api/users - return user info 
* **POST**  /api/users - sign up new user

## session
* **POST**  /api/session - log in user
* **DELETE**  /api/session - log out user

## products
* **GET**  /api/products - returns all products (can filtered by search)
* **GET**  /api/products/:id - returns a product
* **POST**  /api/products - creates a new product
* **PATCH**  /api/products/:id - edit existing product
* **DELETE**  /api/product/:id - remove a product 

## reviews
* **GET**  /api/reviews - returns all reviews for product (can filtered by search)
* **GET**  /api/reviews/:id - returns a review
* **POST**  /api/reviews - creates a new review
* **PATCH**  /api/reviews/:id - edit existing review
* **DELETE**  /api/reviews/:id - remove a review

## carts
...