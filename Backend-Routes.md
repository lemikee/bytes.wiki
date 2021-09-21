## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users/:id` - returns the user's profile page which includes reviews written by them
* `POST /api/users` - sign up a new user

`session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

`businesses`
* `GET /api/businesses` - returns a list of businesses that matches the search terms
* `GET /api/businesses/:id` - returns a specific business's page

`reviews`
* `GET /api/businesses/:id/reviews` - returns all reviews for a specific business
* `GET /api/users/:id/reviews` - returns all reviews from a specific user
* `POST /api/businesses/:id/reviews` - creates a review, written by a user for a business
* `PATCH /api/businesses/:id/review` - edits a review
* `DELETE /api/businesses/:id/review` - removes a review
