### Content Component Structure
* Root
   App
    - Splash Page
    - Navigation Bar
    - Body (Main Content)
    - Footer of Splash Page

## Main Content (User-Facing) Routes

## `Home Splash Page`
When a user is not logged in, this page displays the splash page with navigation to log in or sign up. When a user is logged in, this page displays user features.
* `GET /users/demo`
* `GET /users/signup`
* `GET /users/login`

## `NavBar`
A navbar is displayed across all pages of the app, and contains links to:
* `GET /`
* `GET /demo`
* `GET /users/signup`
* `GET /users/login`
* `GET /users/logout`

## `/users/login`
* `GET /login`
  - get login form
* `POST /login`
  - submit login form

## `/users/signup`
* `GET /signup`
  - get sign up form
* `POST /signup`
  - submit sign up form


## `/parks`
This page displays all parks on the website.
* `GET /parks`
* `GET /parks/new`
  - routes to form page (create new park)

## `/parks/:id`
This page displays a park's page that will include the description and reviews by the logged in user/creator. Each park's page will have an edit button if it belongs to the currently logged in user. Only logged in users can create reviews and add dog parks to their parks list.
* `GET /parks/:id`
  - show a park and its description/reviews
* `PUT /parks/:id`
  - display a form to edit a park
* `GET /reviews`
  - show the reviews of a park
* `POST /reviews`
  - create a review for a park
* `PUT /reviews/:id`
  - edit a review
* `DELETE /reviews/:id`
  - delete a review
* `POST /parksList/:parks_id`
  - button to add dog park to user's parks list

## `/parks/new`
This page displays a form for creating a new park.

Routes to page:
* `GET /parks/new`

Routes from page:
* `POST /parks`

## `/profile`
This page shows a user's profile/account page and their parks list. Logged in users can click a button to remove a dog park from their parks list.
* `GET /profile`
* `DELETE /parksList/:parks_id`
