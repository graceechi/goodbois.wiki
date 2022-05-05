### Content Component Structure
* Root
   App
    - Navigation Bar
    - Body (Main Content)
    - Footer


## Main Content (User-Facing) Routes

## `/`
When a user is not logged in, this page displays the splash page with navigation to log in or sign up. When a user is logged in, this page displays user features.
* `GET /`

## `/login`
* `GET /login`
  - routes to login form
* `POST /login`
  - routes from login form
## `/signup`
* `GET /signup`
  - routes to sign up form
* `POST /signup`
  - routes from sign up form
## `/logout`
* `POST /logout`
  - splash page
## `/parks`
* `GET /parks`
  - park index
* `GET /parks/:id`
  - show a park
* `POST /parks/:id/edit`
  - edit a park
* `POST /parks/:id/delete`
  - delete a park
## `/users`
* `GET /users`
  - user index
* `GET /users/:id`
  - profile component
## `/parks_list`
* `GET /parks_list/:id`
  - parklists index
* `GET /user/:id/parklists/parklist_id`
  - show a parklist
## `/review`
* `GET /parks/:id/review`
  - show a review
* `POST /parks/:id/review`
  - create a review
* `POST /parks/:id/review/:id/edit`
  - edit a review
* `POST /parks/:id/review/:id/delete`
  - delete a review 

