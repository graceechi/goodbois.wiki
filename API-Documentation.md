## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Parks

* A logged in user may edit a particular park without causing a refresh/redirect.
  * `PATCH /parks/:id`

## Parks List
* A logged in user may create a parks list without causing a refresh/redirect.
  * `POST /parklists`
* A logged in user may edit a parks list without causing a refresh/redirect.
  * `PATCH /parklists/:id`
* A logged in user may delete a parks list without causing a refresh/redirect.
  * `DELETE /parklists/:id`


## Reviews
* A logged in user may create a review without causing a refresh/redirect.
  * `POST /parks/park_id/reviews`
* A logged in user may edit a review without causing a refresh/redirect.
  * `PATCH /parks/park_id/reviews/:id`
* A logged in user may delete a review without causing a refresh/redirect.
  * `DELETE /parks/park_id/reviews/:id`