# HTML
* `GET / StaticPagesController#root`
# API Endpoints
### `users`
* `POST /api/users` - sign up
* `POST /api/users/user_id` - user show page
### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
### `properties`
* `GET /api/properties` - returns all products
* `GET /api/properties/:id` - returns product and also for the search feature
### `offers` (cart item)
* `POST /api/offers` - adds item to cart
* `PATCH /api/offers/:id` - update price or financing terms
* `DELETE /api/offers/:id` - removes item
### `favorites`
* `POST /api/favorites` - favorites a property
* `DELETE /api/favorites/:id` - unfavorites a property