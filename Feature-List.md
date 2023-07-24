# Feature List

Welcome to the TheOutdoors wiki!

## 1. Selecting an Activity
 ### Methods: GET
 * Logged in or Logged out Users can search for places based on activity.
 * Logged in or Logged out User can see details for places.
 * Add bunch of places through seed data associated to an activity

## 2. User History Page
 ### Methods:
 * Logged in User can view places they have visited (GET).
 * Logged in User can add place to their history page
 * Logged in User can Delete a visited place if they desire (DELETE).
    > User can delete a place from the list of places they have visited.

## 3. Reviews:
 * Logged in or Logged out User can view the reivew on places (GET).
 * Logged in User can leave a Review on the places they have visited in the history page (POST).
 * Logged in User can also Delete reviews they have left on visited places (Delete).

## 4. Places I want to visit
### Methods: GET, POST, DELETE, PUT
 * Logged In User can view their WishList (GET).
 * Logged In Users can add places to a WishList (POST).
    > User 1 has a wishList and adds places they want to visit.

 * Logged In User have the option to update the status of the places they added to their WishList (PUT).
   > either User can change their status from no-status to emoji-status (OR written status).

 * Logged In User can Delete places from their WishList (DELETE).

## 5. Store/Cart
### Methods: Full CRUD
 * Logged In or Logged out User can view the Store.
   > Website will have shirts, hoodies, hats, and more, associated with each place.

 * Each Place Detail page will have ticket pricing 
     and User can add Tickets to their cart.
 * User can view their cart (GET).
 * User can add items to their cart (POST).
 * User can update (quantity) the items in the cart (PUT).
 * User can remove items in the cart (DELETE).
 * User can view their Purchase history.
 * User can delete from their purchase history.

## Possible extras
### Adding a User Page 
 * A User page has details about the User.
   > the outdoor activities they are intrested in.
 * Logged In User can view their User page.
   > Biography tab
     > Users can add a paragraph about themselves, detailing how they spend their free time.
 * Logged In User can have list of activities
   > Activities Tab 
 * Logged In User will get suggestion based on their activities
   > On the User page Users will get suggestions based on the activities they have provided.
### Adding a Chat feature
 * Live Chat feature between user and managment

## APIs
 * Location
 * weather