# /login
## Log in page

This page displays a login form.

GET /login

POST /login

# /signup
## Sign up page
This page displays a signup form.

GET /signup

POST /signup

# /
## Landing Page
This page displays featured products. It includes a navigation bar with login/signup or logout buttons. Logged-in users can add products to their cart or wishlist directly from this page.

GET /

POST /wishlist/:productId

DELETE /wishlist/:productId

POST /cart/:productId

# /products
## Create product page
This page displays a form for a logged-in user to add a new product.

POST /products

# /products/:id
## Product detail page
This page displays detailed product info, price, and reviews. Logged-in users can add the product to their cart or wishlist; and post, edit, or delete their own reviews.

GET /products/:id

PUT /products/:id (only by product owner)

DELETE /products/:id (only by product owner)

POST /products/:id/reviews

PUT /reviews/:id (only by review author)

DELETE /reviews/:id (only by review author)

POST /wishlist/:productId

DELETE /wishlist/:productId

POST /cart/:productId

# /my-products
## My Products page
This page displays a list of all products created by the currently logged-in user. Each product includes “Edit” and “Delete” buttons. The page is only accessible when logged in.

GET /my-products

# /cart
## Shopping cart page
This page displays the user's cart. Users can remove items or complete a transaction.

GET /cart

DELETE /cart/:productId

POST /checkout

# /wishlist
## Wishlist page
Displays all products the user has wishlisted, with options to remove them.

GET /wishlist

DELETE /wishlist/:productId