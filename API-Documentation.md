## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Parks
* `PATCH /parks/:id` - Edit a Particular Park

## ParkLists
* `POST /parklists` - Create Parklist
* `PATCH /parklists/:id` - Edit Parklist
* `DELETE /parklists/:id` - Delete a particular Parklist
* `DELETE /parklists` - Delete all Parklist


## Reviews
* `POST /parks/park_id/reviews` - Create a Review
* `PATCH /parks/park_id/reviews/:id` - Edit a review
* `DELETE /parks/park_id/reviews/:id` - Delete a review