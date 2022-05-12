## HTML
GET / StaticPagesController#root

## API Endpoints
### `users`
- `GET /api/users/:id` - Return users's information
- `POST /api/users` - Create new user
### `sessions`
- `POST /api/session`- Logs user in
- `DELETE /api/session` - Logs user out
### `products`
- `GET /api/products/:search_term` - Return search results
- `GET /api/products/:id` -Return product with corresponding id
### `categories`
- `GET /api/categories/` - Return list of products categories
### `reviews`
- `POST /api/users/:user_id/reviews` - Submit a review
- `DELETE /api/users/:user_id/reviews/:product_id` - Delete a review
- `PATCH /api/users/:user_id/reviews/:product_id` - Edit a review
### `cart_items`
- `GET /api/cart_items/:id` - Fetch item from cart
- `POST /api/cart_items/:id` - Add item to cart
- `PATCH /api/cart_items/:id` - Update cart item 
- `DELETE /api/cart_items/:id` - Remove cart item 