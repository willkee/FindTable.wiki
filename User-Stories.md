# User Authentication
## Demo
#### As a demo user:
> * I want to skip authentication at the click of a button.
> * I expect to find a demo user button in both the log in and sign up forms.
> * I want to do everything a normal user can do.
> * I do not expect to be able to change demo-user account settings.

## Non-user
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

## Log in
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


# Restaurants
## Create a restaurant listing
#### As a logged in user:
> * I want to create a new restaurant listing with all its details in a form.
#### When I submit:
> * I expect to be redirected to the new listing
#### When I'm creating a new listing:
> * I expect to be able to detail the kind of cuisine the restaurant is
> * I expect to be able to provide information regarding the restaurant's hours, location, contact information, and other related details.

## Read restaurant listings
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

## Update a restaurant listing
#### When I am logged in as a user:
> * I want to edit any restaurant listings I own by clicking an edit button.
> * I expect to be taken to a form page identical to creating a new restaurant listing pre-populated with the previous values.

## Delete a restaurant listing
#### When I am logged in as a user:
> * I want to be able to delete my restaurant listings