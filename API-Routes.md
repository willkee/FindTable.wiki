# API ROUTES
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Authentication
* Users can sign up for a new account through a modal.
  * `POST /api/users`

* Users can log in to an existing account through a modal.
  * `POST /api/session`

* A user who is currently logged in can choose to log out.
  * `DELETE /api/session`

## Restaurants
* A logged in user can view restaurants, create restaurants, update restaurants details for restaurants they have created, and delete restaurants they have created without causing a refresh/redirect.
  * `GET /api/restaurants`
  * `GET /api/restaurants/:id`
  * `POST /api/restaurants`
  * `PUT /api/restaurants/:id`
  * `DELETE /api/restaurants/:id`

## Reservations
* A logged in user can create a reservation, update the reservation, and delete the reservation without causing a refresh/redirect
  * `GET /api/reservations`
  * `GET /api/reservations/:id`
  * `POST /api/reservations`
  * `PUT /api/reservations/:id`
  * `DELETE /api/reservations/:id`

## Reviews
* A logged in user can create a review, update the review, and delete the review without causing a refresh/redirect
  * `GET /api/reviews`
  * `POST /api/reviews`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`

## Favorites
* A logged in user can add a restaurant to their list of favorites
  * `GET /api/favorites`
  * `POST /api/favorites`
  * `DELETE /api/favorites/:id`
