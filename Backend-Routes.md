# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
  * `POST /api/auth/login` - login
  * `POST /api/auth/logout` - logout
  * `POST /api/auth/signup` - signup

## Listings Feed
* `GET /api/listings` - Displays a feed of current listings

## Listing
* `GET /api/listing_routes/:id`
* `POST /api/listing_routes/add_listing` - Create a Listing
* `PATCH /api/listing_routes/:id/edit` - Edit user listing
* `DELETE /api/listing_routes/:id/delete` - Delete user listing

## Brands
* `GET /api/brands` - Displays all brands listed

## Shopping Cart
* `GET /api/cart_routes/:id` - Displays current shopping cart for session user
* `POST /api/cart_routes/add_item` - Add item to user's shopping cart
* `PATCH /api/shopping_cart_routes/:id/:itemId/edit` - edits item in a cart (change number of items)
* `DELETE /api/shopping_cart_routes/:id` - empties all items from cart

## Shops / Boutiques
* `GET /api/shop_routes` - Displays list of shops
* `GET /api/shop_routes/:id` - View boutique shop

Likes
Brands
Shops