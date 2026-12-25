# Architecture

DevTinder is a small full-stack application with a Vite/React frontend and an
Express/MongoDB backend. The backend also attaches a Socket.IO server to its
HTTP server.

## Component overview

```mermaid
flowchart LR
    Browser["Browser"]
    UI["React UI<br/>Vite :5173"]
    API["Express API<br/>HTTP server : PORT"]
    Socket["Socket.IO<br/>event handlers are placeholders"]
    Auth["JWT cookie authentication<br/>auth middleware"]
    Routes["Route handlers<br/>auth, profile, request, user"]
    Models["Mongoose models<br/>User, ConnectionRequest"]
    Mongo[("MongoDB")]

    Browser --> UI
    UI -->|"Axios REST requests<br/>credentials enabled"| API
    UI -. "Socket.IO client foundation" .-> Socket
    API --> Routes
    Routes --> Auth
    Routes --> Models
    Models --> Mongo
    API --- Socket
```

## Backend

- `src/app.js` configures JSON parsing, cookie parsing, CORS, route mounts, the
  HTTP server, and Socket.IO. It connects to MongoDB before listening.
- `src/routes/` contains the authentication, profile, connection-request, and
  user/feed endpoints. See the [API reference](API.md).
- `src/middlewares/auth.js` verifies the JWT cookie and loads the authenticated
  user.
- `src/models/` defines the user and connection request MongoDB documents.
  See the [database design](DB_DESIGN.md) for fields, relationships, and
  indexes.
- `src/config/database.js` connects Mongoose using
  `DATABASE_CONNECTION_STRING`.
- `src/utils/validations.js` contains request data validation.

## Frontend

- `devTinderUI/src/App.jsx` defines routes for the feed, login, profile,
  connections, requests, and chat screen.
- Components under `devTinderUI/src/components/` render the screens and
  interact with the backend through Axios.
- `devTinderUI/src/utils/` contains Redux slices/store and the API base URL.
  User state is persisted in browser storage.
- For local development, the API base URL is `http://localhost:7777`, and the
  backend permits the Vite origin `http://localhost:5173`.

## Data and authentication flow

1. The frontend submits sign-up or login credentials to the API.
2. The backend validates credentials, stores password hashes with bcrypt, and
   returns a one-day JWT in the `token` cookie.
3. The frontend sends that cookie with credentialed API calls.
4. Authentication middleware verifies the token and loads the user before
   protected route handlers run.
5. Route handlers read or update MongoDB through the Mongoose models.

## Current boundaries

- The chat screen currently displays placeholder content, and backend Socket.IO
  handlers do not yet implement rooms or message delivery.
- The frontend selects `/api` as its API base outside localhost, but this
  repository does not configure a production reverse proxy or `/api` route
  prefix. Production deployment needs matching routing and CORS configuration.
