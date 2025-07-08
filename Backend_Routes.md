Note: The following backend api routes are just a rough draft of what and where our actual API will do and go


Authentication_________________________________
POST /api/auth/signup    create/register a user
POST /api/auth/login     sign in as a registered user
POST /api/auth/logout    sign out current user
GET /api/auth/me         get current user


Products_______________________________________
GET /api/products (with pagination, filtering)   Get all products
GET /api/products/:id                            Get product by product id
POST /api/products (authenticated)               Post a new product for sale
PUT /api/products/:id (owner only)               Update a current product listing
DELETE /api/products/:id (owner only)            DELETE a product listing
GET /api/users/:id/products (seller's products)  Get all products by artist (user id)

Reviews_________________________________________
GET /api/products/:id/reviews                   see all reviews for a product
POST /api/products/:id/reviews (authenticated)  create a review for a product
PUT /api/reviews/:id (owner only)               edit a review for a product (author of review?)
DELETE /api/reviews/:id (owner only)            delete a review for a product (author of review?)

Shopping Cart___________________________________
GET /api/cart (authenticated)                   view cart
POST /api/cart/items (authenticated)            add to cart
PUT /api/cart/items/:id (authenticated)         update cart
DELETE /api/cart/items/:id (authenticated)      delete from cart
POST /api/cart/checkout (authenticated)         finalize cart and close transaction

Wishlist________________________________________
GET /api/wishlist (authenticated)               view wishlist
POST /api/wishlist/items (authenticated)        add to wishlist
DELETE /api/wishlist/items/:id (authenticated)  remove from wishlist