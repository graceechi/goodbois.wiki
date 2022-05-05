## Content Component Structure
* Root
   App
    - Navigation Bar
    - Body (Main Content)
    - Footer


### Main Content (User-Facing) Routes

* `GET /`
  - splash page
* `GET /login`
  - routes to login form
* `POST /login`
  - routes from login form
* `GET /signup`
  - routes to sign up form
* `POST /signup`
  - routes from sign up form
* `POST /logout`
  - splash page
* `GET /parks`
  - park index
* `GET /parks/:id`
  - show a park
* `POST /parks/:id/edit`
  - edit a park
* `POST /parks/:id/delete`
  - delete a park
* `GET /users`
  - user index
* `GET /users/:id`
  - profile component
* `GET /parks/:id`
  - parklists index
* `GET /parks/:id/review`
  - show a review
* `GET /user/:id/parklists/parklist_id`
  - show a parklist
  

