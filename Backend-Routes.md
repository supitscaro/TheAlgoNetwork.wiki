## Users
* A user can sign up for an account.
   * `POST /api/users`

## Session
* A user can log in, log out, or stay logged in.
   * `GET /api/session`
   * `POST /api/session`
   * `DELETE /api/session`

## Problems
* A logged in user may view and mark a problem as solved or review.
   * `GET /api/problems`

## Reviews
* A logged in user mark a problem as review.
   * `GET /api/problems:id`
   * `POST /api/problems/:id`
   * `DELETE /api/problems/:id`
