## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* `POST /api/users` - Sign Up
* `GET /api/users` - User Index (all Users)
* `GET /api/users/user_id` - Single User


## Session
* `POST /api/session` - Sign In
* `DELETE /api/session` - Sign Out


## Parks
* `GET /api/parks` - Park Index (all Parks)
* `GET /api/parks/:id` - Single Park
* `POST /api/parks` - Create a New Park
* `PATCH /api/parks/:id` - Edit a Particular Park
* `DELETE /api/parks/:id` - Delete a Particular Park


## ParkLists
* `GET /api/parklists` - Parklist Index
* `GET /api/parklists/:id` - Single Parklist
* `POST /api/parklists` - Create Parklist
* `PATCH /api/parklists/:id` - Edit Parklist
* `DELETE /api/parklists/:id` - Delete a particular Parklist
* `DELETE /api/parklists` - Delete all Parklist


## Reviews
* `POST /api/parks/park_id/reviews` - Create a Review
* `PATCH /api/parks/park_id/reviews/:id` - Edit a review
* `DELETE /api/parks/park_id/reviews/:id` - Delete a review