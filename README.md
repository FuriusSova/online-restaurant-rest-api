# Online restaurant REST API

An Express application for browsing restaurant dishes, promotions and team profiles. Registered users can comment on dishes and manage favorites. Mongoose defines the MongoDB documents, and Passport handles local login and JWT authentication.

## Route guide

| Path | Purpose |
| --- | --- |
| `/users/signup` and `/users/login` | POST a JSON object with `username` and `password`. Login returns a `token`. |
| `/dishes` and `/dishes/:dishId` | Browse dishes or retrieve one dish. Administrative handlers manage menu content. |
| `/dishes/:dishId/comments` | Read comments or submit a comment as an authenticated user. |
| `/favorites` and `/favorites/:dishId` | Manage a user's saved dishes. |
| `/promotions` and `/leaders` | Browse offers and restaurant leadership profiles. |

For protected requests, send `Authorization: Bearer <token>`. See [the routers](routes/) for individual methods and [the models](db/) for field definitions.

## Local setup and missing entry point

Run `npm ci` with Node.js and npm. Prepare a development MongoDB instance and provide private values for `mongoUrl` and `secretKey` in the configuration used by the app.

**The checked-in app needs a server bootstrap.** The start script references `bin/www`, which is absent. [app.js](app.js) exports the Express app. Restore the launcher, connect Mongoose to the database and initialize Passport before mounting protected routes.

Once the server is listening, try `GET /dishes` first. Then register a test account, log in and use the returned token to exercise favorites.
