# DevTinder

DevTinder is a developer networking application inspired by swipe-based
matchmaking platforms. Developers can create profiles, discover other users,
and send or review connection requests.

## Objective

Help developers find peers and build professional connections through a
profile-based discovery and connection workflow.

## Features

- Sign up and log in with email and password.
- Edit a profile with a photo, bio, age, gender, and skills.
- Browse a paginated feed of developers.
- Send or ignore connection requests, and accept or reject received requests.
- View sent requests and accepted connections.
- Client-side routes for feed, profile, connections, requests, and chat.

The chat screen and Socket.IO event handlers are currently scaffolding; live
messaging is not implemented.

## Tech stack

- **Frontend:** React, Vite, React Router, Redux Toolkit, Redux Persist,
  Axios, Tailwind CSS, DaisyUI
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JWT in an HTTP cookie; bcrypt password hashing
- **Realtime foundation:** Socket.IO (event handlers are currently empty)

## Prerequisites

- Node.js 18 or later and npm
- A MongoDB instance, local or hosted (for example, MongoDB Atlas)

## Installation

1. Clone the repository and open a terminal in the project root.
2. Install backend dependencies:

   ```sh
   npm install
   ```

3. Install frontend dependencies:

   ```sh
   cd devTinderUI
   npm install
   cd ..
   ```

4. Create a `.env` file in the project root and configure the variables below.
5. Ensure your MongoDB instance is running and the connection string is valid.

## Environment variables

The backend loads `.env` from the repository root. Do not commit credentials or
secret values.

| Variable | Purpose | Example |
| --- | --- | --- |
| `PORT` | Port used by the backend HTTP/Socket.IO server | `7777` |
| `DATABASE_CONNECTION_STRING` | MongoDB connection URI | `mongodb://127.0.0.1:27017/devtinder` |
| `JWT_SECRET_KEY` | Secret used to sign and verify JWTs | Generate a long, random secret |

Example root `.env`:

```dotenv
PORT=7777
DATABASE_CONNECTION_STRING=mongodb://127.0.0.1:27017/devtinder
JWT_SECRET_KEY=replace-with-a-long-random-secret
```

The frontend is configured for local development at `http://localhost:5173`;
the backend CORS policy allows that origin, and the frontend uses
`http://localhost:7777` for its local API base URL.

## Run the application

Start the backend from the repository root:

```sh
npm start
```

The backend connects to MongoDB before it starts listening. In a separate
terminal, start the frontend:

```sh
cd devTinderUI
npm run dev
```

Open the Vite URL printed in the terminal (normally
`http://localhost:5173`). The root package also defines `npm run dev` for the
backend, using `nodemon`; use it only if `nodemon` is available in your
environment.

Optional frontend checks:

```sh
cd devTinderUI
npm run lint
npm run build
```

## Documentation

- [API documentation](docs/API.md) — routes, parameters, authentication, and
  request examples.
- [Architecture documentation](docs/ARCHITECTURE.md) — application components,
  request flow, data models, and current implementation boundaries.
- [Database design](docs/DB_DESIGN.md) — collections, fields, relationships,
  indexes, access patterns, and integrity notes.
