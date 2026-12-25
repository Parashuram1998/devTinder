# API documentation

The API is implemented by the Express backend. In local development, use
`http://localhost:7777` as the base URL. All routes below are mounted at `/`
and accept/return JSON unless noted otherwise.

## Authentication

Successful sign-up and login responses set a `token` cookie containing a
one-day JWT. Protected routes require that cookie. Browser clients making
cross-origin requests must send credentials (for example, Axios
`withCredentials: true`).

## Routes

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/signup` | No | Create an account. Body: `firstName`, `lastName`, `email`, `password`. |
| `POST` | `/login` | No | Log in. Body: `email`, `password`. |
| `POST` | `/logout` | Yes | Clear the login cookie. |
| `GET` | `/profile/view` | Yes | Return the authenticated user's profile. |
| `PATCH` | `/profile/edit` | Yes | Update allowed profile fields: `firstName`, `lastName`, `age`, `gender`, `photoUrl`, `about`, and `skills`. |
| `PATCH` | `/profile/forgotPassword` | No | Change a password. Body: `email`, `password`. |
| `POST` | `/request/send/:status/:toUserId` | Yes | Create a connection request; `status` is `interested` or `ignored`. |
| `POST` | `/request/review/:status/:requestId` | Yes | Review a pending request addressed to the caller; `status` is `accepted` or `rejected`. |
| `GET` | `/user/request/received` | Yes | List incoming requests with `interested` status. |
| `GET` | `/user/request/sent` | Yes | List outgoing requests with `interested` status. |
| `GET` | `/user/connection` | Yes | List accepted connections. |
| `GET` | `/user/feed` | Yes | List users not already involved in a connection request. |

The feed accepts optional `page` (default `1`) and `limit` (default `10`)
query parameters. The limit is capped at `50`.

## Examples

Create an account:

```http
POST /signup
Content-Type: application/json

{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "email": "ada@example.com",
  "password": "use-a-strong-password"
}
```

Send a connection request (include the login cookie):

```http
POST /request/send/interested/USER_ID
Cookie: token=JWT
```

Review a received request:

```http
POST /request/review/accepted/REQUEST_ID
Cookie: token=JWT
```

## Notes

- Protected routes are authenticated through the `token` cookie, not an
  `Authorization` header.
- Request validation and error response formats vary between routes; check the
  response status and body for each operation.
- Socket.IO is initialized by the backend, but its `joinChat` and
  `sendMessage` handlers are empty. There is no messaging API or working
  realtime chat flow yet.
