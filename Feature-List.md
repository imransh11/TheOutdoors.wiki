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
 * Logged in User can add place
 * Logged in User can Delete a visited place if they desire (DELETE).
    > User can delete a place from the list of places they have visitd.

## 3. Reviews:
 * Logged in or Logged out User can view the reivew on places (GET).
 * Logged in User can leave a Review on the places they have visited in the history page (POST).
 * Logged in User can also Delete reviews they have left on visited places (Delete).

## 4. User WishList
### Methods: GET, POST, DELETE, PUT
 * Logged In Users can create more than one WishList (POST).
    > User 1 creates wishList for places where they want to hike.

    > User 1 creates another wishList for museums they wish to visit.
 * Logged In User can Delete their WishLists (DELETE).
 * Logged In User can add places to their WishList, updateting the WishList (PUT).
 * Logged In User can Delete places from their WishList (DELETE).
    > User created WishList1 and added two places in WhishList1, Place A and Place B.

    > User later deletes Place B from WishList1, and WishList1 now only has Place A.

## 5. Store/Cart
### Methods: Full CRUD
 * Logged In or Logged out User can view the Store.
   > Website will have its own store for shirts, hoodies, hats, and more.

 * Each Place Detail page will have ticket pricing 
     and User can add Tickets to their cart.
 * User can update the items in the cart.
 * User can remove the items in the cart.

## 6. User Page
### Methods: 
 * A User page has details about the User.
   > the outdoor activities they are intrested in.
 
 * Logged In User can view their User page.
   > Biography tab
 * Logged In User can Update their Bio Page.
 * Logged In User can have list of activities
   > Activities Tab
 * Logged In User can view places they have visited
   > Visited places Tab
 * Logged In User will get suggestion based on their activities
   > On the User page

## APIs
 * Location
 * weather