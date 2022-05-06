### Content Component Structure
* Root
   App
    - Navigation Bar
    - Body (Main Content)
    - Footer


## Main Content (User-Facing) Routes

## `Home Splash Page`
When a user is not logged in, this page displays the splash page with navigation to log in or sign up. When a user is logged in, this page displays user features.
* `GET /`
* `GET /demo`
* `GET /signup`
* `GET /login`

## `NavBar`
A navbar is displayed across all pages of the app, and contains links to:
* `GET /demo`
* `GET /signup`
* `GET /login`
* `GET /logout`

## `/users/login`
* `GET /login`
  - routes to login form
* `POST /login`
  - routes from login form

## `/users/logout`
* `POST /logout`

## `/users/signup`
* `GET /signup`
  - routes to sign up form
* `POST /signup`
  - routes from sign up form


## `/parks` & `/parks/:id/reviews`
This page displays a park's page that will include the description and reviews by the logged in user/creator. Each park's page will have an edit button if it belongs to the currently logged in user. Only logged in users can create reviews.
* `GET /parks/:id`
  - show a park and its description/reviews
* `POST /parks/new`
  - display a form to create a park
* `POST /parks/:id/edit`
  - display a form to edit a park
* `GET /reviews`
  - show the reviews of a park
* `POST /reviews`
  - create a review for a park
* `PATCH /reviews/:id`
  - edit a review
* `DELETE /reviews/:id`
  - delete a review

## `/profile`
This page shows a user's profile/account page and their parks list. Logged in users can add and remove dog parks (buttons) from their parks list.
* `GET /profile`
* `POST /add`
* `POST /remove`
