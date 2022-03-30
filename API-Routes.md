# API ROUTES
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Restaurants
* A logged in user can view restaurants, create restaurants, update restaurants details for restaurants they have created, and delete restaurants they have created without causing a refresh/redirect.
  * `GET /api/restaurants`
  * `GET /api/restaurants/:id`
  * `POST /api/restaurants/:id`
  * `PUT /api/restaurants/:id`
  * `DELETE /api/restaurants/:id`

## Restaurant Reservations
* A logged in user can create a reservation, update the reservation, and delete the reservation without causing a refresh/redirect
  * `POST /api/reservations/:id`
  * `PUT /api/reservations/:id`
  * `DELETE /api/reservations/:id`

## Restaurant Reviews
* A logged in user can create a review, update the review, and delete the review without causing a refresh/redirect
  * `GET /api/reviews`
  * `POST /api/reviews/:id`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`