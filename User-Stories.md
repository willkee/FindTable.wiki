# **Index**
* [User Authentication](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=Restaurants-,User%20Authentication,-Demo)
* [Restaurants](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=or%20/login%20page.-,Restaurants,-%2D%20Return%20to%20Top)
* [Reservations](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=my%20restaurant%20listings-,Reservations,-%2D%20Return%20to%20Top)
* [Ratings & Reviews](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=will%20be%20deleted-,Ratings%20%26%20Reviews,-%2D%20Return%20to%20Top)
* [Favorites](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=redacted%27%20review%20box.-,Favorites,-%2D%20Return%20to%20Top)




# User Authentication
## Demo
#### As a demo user:
> * I want to skip authentication at the click of a button.
> * I expect to find a demo user button in both the log in and sign up forms.
> * I want to do everything a normal user can do.
> * I do not expect to be able to change demo-user account settings.

## Non-User
#### As an unregistered user:
> * I want to be able to explore FindTable without having to create an account.
> * I want to search for restaurants by cuisine or name.
> * I want to see restaurants.

## Sign Up
#### As a new user:
> * I want to sign up for FindTable via a sign-up form.
#### When I'm on the /signup page:
> * I would like to just enter my email, first name, last name, age, password and confirmed password on a clearly laid out form.
> * I do not like captchas.
> * I expect to be redirected to the home page upon successful sign up.
#### When I enter invalid data on the sign-up form:
> * I would like the website to display errors and keep all input except for the password and confirmed password.
> * I want to see why my input failed and I do not want to enter in information again.

## Log In
As a logged out user:
> * I want to be able to log in to the website via a log-in form.
#### When I'm on the /login page:
> * I would like to enter my email and password on a clearly laid out form.
> * After logging in, I want to be redirected to my newsfeed.
#### When I enter invalid data on the log-in form:
> * I would like the website to display errors and keep all input except for the password and confirmed password.
> * I want to see why my input failed and I do not want to enter in information again.

## Log Out
#### As a logged in user:
> * I want to log out by clicking Log out or Sign out in the user icon dropdown menu within the navigation bar.
#### While on any page of the site:
> * I expect to find a log out option in the user icon dropdown menu within the navigation bar.
> * I expect to be redirected to the /welcome or /login page.


# Restaurants - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=Insights-,User%20Stories,-Edit)
## Create a restaurant listing
#### As a logged in user:
> * I want to create a new restaurant listing with all its details in a form.
#### When I submit:
> * I expect to be redirected to the new listing
#### When I'm creating a new listing:
> * I expect to be able to detail the kind of cuisine the restaurant is
> * I expect to be able to provide information regarding the restaurant's hours, location, contact information, and other related details.

## Read Restaurant Listings
#### Regardless of being logged in:
> * I expect to be able to view all restaurant listings available
> * I expect to be able to see reviews for each of those restaurants
#### When I'm on the restaurant listings page:
> * I expect to view all restaurants with key details and a rating in a succinct container.
> * I expect to be able to search for a restaurant according to the suggested search variables. (i.e. cuisine, location, or name)
#### When I search for a restaurant:
> * I expect to see a list of restaurants that match the searched term.
#### When I search for a specific restaurant:
> * I expect to be redirected to the specific restaurant's page.
#### When I am logged in as a user:
> * I expect to see a list of restaurants that I own and can make changes to.

## Update a Restaurant Listing
#### When I am logged in as a user:
> * I want to edit any restaurant listings I own by clicking an edit button.
> * I expect to be taken to a form page identical to creating a new restaurant listing pre-populated with the previous values.

## Delete a Restaurant Listing
#### When I am logged in as a user:
> * I want to be able to delete my restaurant listings

# Reservations - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=Insights-,User%20Stories,-Edit)
## Create Reservation
#### As a logged in user:
> * I want to be able to create a reservation for a specific restaurant
> * When I click on an available time slot I expect the reservation form modal to appear
> * When the create reservation modal is displayed I expect to be able to be able to fill out the necessary form data and click submit to create the reservation

## Read Reservations
#### As a logged in or logged out user:
> * I want to be able to view open reservation time slots for a specific restaurant
> * When I am on the home page or discover/explore page I expect to see the nearest 3 available time slots for a specific restaurant
> * When I am on a specific restaurant's page I expect to see all available time slots for a specific restaurant

## Update Reservation
#### As a logged in user:
> * I want to be able to update a reservation for a specific restaurant
> * When I'm on my profile page I expect my current reservations to be displayed if I click on the reservations tab
> * When a current reservation is displayed I expect to be able to click 'modify' to display the reservation edit modal and upon submitting, the reservation will be updated

## Delete Reservation
#### As a logged in user:
> * I want to be able to delete a reservation for a specific restaurant
> * When I'm on my profile page I expect my current reservations to be displayed if I click on the 'reservations' tab
> * When a current reservation is displayed I expect to be able to click 'delete' to display the reservation edit modal and upon submitting, the reservation will be deleted



# Ratings & Reviews - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=Insights-,User%20Stories,-Edit)
## Create a rating and review
#### As a logged in user:
> * I want to be able to leave a rating with a review of a restaurant that I have had a reservation at

#### As an unregistered user:
> * I expect to be prompted to sign in if I would like to leave a review for a restaurant

## Read Ratings and Reviews
#### As a logged in user:
> * I want to be able to see my previous reviews and which restaurant they belong to
> * I expect to see all the other reviews for the restaurant I am also leaving a review on

#### As an unregistered user:
> * I want to be able to see all the reviews of a restaurant

## Update Ratings and Reviews
#### As a logged in user:
> * I expect there to be an edit button attached to any review that belongs to me
> * I expect to be taken to a form that pre-populates previous review I left, but does not allow me to edit it, but add an update if I have revisited the restaurant.
> * I want to be able to change my rating of the restaurant.

## Delete Ratings and Reviews
#### As a logged in user:
> * I expect there to be a delete button to remove the review I have left.
> * I expect my previous review to be removed and replaced with a 'redacted' review box.


# Favorites - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#:~:text=Insights-,User%20Stories,-Edit)
## Adding to Favorites
#### As a logged in user:
> * I expect to see a 'heart' icon on a restaurant's page which indicates the ability to be added to a 'favorites' list.
#### As an unregistered user:
> * I expect to be directed to the sign in page if I try to add a favorite.

## Viewing Favorites
#### As a logged in user:
> * I expect to see a list of my favorite restaurants that I have chosen to add

## Deleting Favorites
#### As a logged in user:
> * I want to be able to delete a favorited restaurant from either the restaurant's page itself by clicking the 'heart' again or clicking the delete button in the favorites list.
