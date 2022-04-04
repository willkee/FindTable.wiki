## Session
  * Session state will display information on the user who is logged in

## Restaurants
  * Restaurant info stored as normalized data (key = id of restaurant)
    * Array of Review IDs within each restaurant
    * dispatch at home page
    * prop drilling specific data to each restaurant's individual page
    * data type: dictionary 

## Reviews
  * Reviews data
    * Each review will have a user/owner ID
    * dispatch at home page
    * prop drilling specific data to each restaurant's individual page
    * data type: dictionary
 
## Users
  * Another state with the users info in a normalized dictionary
  * Favorites data as a list with restaurant IDs
  * dispatch at home page
  * prop drilling specific data to each restaurant's individual page
    * data type: dictionary

