# Organization
* Root
  * App
    * Navbar
      * left Navbar - for writing reviews
      * right Navbar - for login, sign up
      * search bar
  * Main
    * locations
 * Footer

# Frontend Routes

* / (not logged in)
  * splash
* /login
  * SessionForm component - Form for log in
* /signup 
  * SessionForm component - Form for signing up
* /users/:userId
  * UserShow component - shows user's profile
* /reviews/new
  * ReviewForm component - create a new review
* /reviews/:reviewId
  * ReviewForm component - shows a specific review 
* /reviews/:reviewId/edit
  * ReviewForm component - edits a review
* /businesses 
  * BusinessIndex component - shows all businesses
* /businesses/:businessId
  * BusinessIndex component - shows a specific business

