## HTML
GET / StaticPagesController#root

## API Endpoints
### `users`
- `GET /api/users/:id` - Return users's information
- `POST /api/users/new` - Create new user
### `sessions`
- `POST /api/session`- Logs user in
- `DELETE /api/session` - Logs user out
### `products`
- `GET /api/products/search/:search_term` - Return search results
- `GET /api/products/:id` -Return product with corresponding id and its reviews
- `GET /api/:category_id/products - Return index of products of given category
### `categories`
- `GET /api/categories/` - Return list of products categories
### `reviews`
- `POST /api/reviews` - Submit a review
- `DELETE /api/reviews/:id` - Delete a review
- `PATCH /api/reviews/:id` - Edit a review
### `cart_items`
- `GET /api/cart_items` - Fetch items from cart
- `POST /api/cart_items` - Add item to cart
- `PATCH /api/cart_items/:id` - Update cart item 
- `DELETE /api/cart_items/:id` - Remove cart item 