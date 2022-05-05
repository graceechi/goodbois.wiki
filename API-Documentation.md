## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* `POST /users` - Sign Up
* `GET /users` - User Index (all Users)
* `GET /users/user_id` - Single User


## Session
* `POST /session` - Sign In
* `DELETE /session` - Sign Out


## Parks
* `GET /parks` - Park Index (all Parks)
* `GET /parks/:id` - Single Park
* `POST /parks` - Create a New Park
* `PATCH /parks/:id` - Edit a Particular Park
* `DELETE /parks/:id` - Delete a Particular Park


## ParkLists
* `GET /parklists` - Parklist Index
* `GET /parklists/:id` - Single Parklist
* `POST /parklists` - Create Parklist
* `PATCH /parklists/:id` - Edit Parklist
* `DELETE /parklists/:id` - Delete a particular Parklist
* `DELETE /parklists` - Delete all Parklist


## Reviews
* `POST /parks/park_id/reviews` - Create a Review
* `PATCH /parks/park_id/reviews/:id` - Edit a review
* `DELETE /parks/park_id/reviews/:id` - Delete a review