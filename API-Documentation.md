## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Parks List
* A logged in user may add a park to their parks list without causing a refresh/redirect.
  * `POST /parksList/:parks_id`
* A logged in user may delete a park to their parks list without causing a refresh/redirect.
  * `DELETE /parksList/:parks_id`


## Reviews
* A logged in user may delete a review without causing a refresh/redirect.
  * `DELETE /reviews/:id`