# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information, cart history and favorites
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns all products
+ `GET /api/products/:id` - returns product

### `cart_items`
+ `GET /api/cart_items` - returns items inside of the cart
+ `POST /api/cart_items` - adds a item into the cart
+ `DELETE /api/cart_item/:id ` - deletes a cart item

### `reviews`
+ `GET /api/reviews` - returns list of reviews for a product
+ `POST /api/reviews/:id` - creates new review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - deletes the current users review

### `favorites`
+ `POST /api/favorites` - favorite a product
+ `DELETE /api/favorites/:id` - unfavorite a product


