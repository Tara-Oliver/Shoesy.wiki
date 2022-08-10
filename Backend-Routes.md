# Backend Routes

## HTML

* `GET/ StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - shows a users profile page
* `POST /api/users` - sign up a new user

### `session`
* `POST /api/session` - sign in existing user
* `DELETE /api/session` - sign out

### `products`
* `GET /api/categories/:category_id/products` - show all products for a selected category
* `GET /api/categories/:category_id/products/:id` - show details for a specific product

### `reviews`
* `POST /api/:product_id/reviews` - add a new review to a product
* `GET /api/products/:product_id/reviews` - show all reviews for a specific product 

### `cart`
* `GET /api/carts/:id` - show all information about a user's cart
* `PATCH /api/carts/:id` - update information in a user's cart

