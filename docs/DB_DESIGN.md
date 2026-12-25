# Database design

DevTinder uses MongoDB through Mongoose. Its current data model has two
collections: users and connection requests. Collection names below reflect
Mongoose's default model-name pluralization.

## Entity relationship

```mermaid
erDiagram
    USERS ||--o{ CONNECTION_REQUESTS : "sends (fromUserId)"
    USERS ||--o{ CONNECTION_REQUESTS : "receives (toUserId)"

    USERS {
        ObjectId _id PK
        string firstName
        string lastName
        string email UK
        number age
        string gender
        string password
        string photoUrl
        string about
        string[] skills
        date createdAt
        date updatedAt
    }

    CONNECTION_REQUESTS {
        ObjectId _id PK
        ObjectId fromUserId FK
        ObjectId toUserId FK
        string status
        date createdAt
        date updatedAt
    }
```

Each connection request references two user documents. The relationship is
stored as a separate document rather than embedded in a user, so request state
can be queried and changed independently of either profile.

## Collections

### `users`

Defined by `src/models/user.js`.

| Field | Type | Constraints and behavior |
| --- | --- | --- |
| `_id` | `ObjectId` | MongoDB document identifier. |
| `firstName` | String | Required; 3–20 characters. |
| `lastName` | String | String; no schema-level required or length constraint. |
| `email` | String | Required, trimmed, lowercased, validated as an email, and marked unique. |
| `age` | Number | Optional; minimum 18. |
| `gender` | String | Optional; allowed values are `Male`, `Female`, or `Other` when set. |
| `password` | String | Stores a bcrypt hash for passwords created through sign-up; schema validates strong-password format but does not mark the field required. |
| `photoUrl` | String | Optional; URL-validated; defaults to the application's generic profile image URL. |
| `about` | String | Optional; defaults to `I am a developer!!`. |
| `skills` | Array of strings | Optional; the schema declares `minItems: 0` and `maxItems: 10`. Verify actual length enforcement before relying on these options as Mongoose array validators. |
| `createdAt`, `updatedAt` | Date | Added and maintained by Mongoose timestamps. |

Profile and feed responses should expose only public profile fields. The
connection-list queries explicitly populate a safe-field projection. The
password field is not marked `select: false` in the schema, so API handlers
should avoid returning it.

### `connectionrequests`

Defined by `src/models/connectionRequest.js`.

| Field | Type | Constraints and behavior |
| --- | --- | --- |
| `_id` | `ObjectId` | MongoDB document identifier. |
| `fromUserId` | `ObjectId` | Required reference to a `User`. |
| `toUserId` | `ObjectId` | Required reference to a `User`. |
| `status` | String | Enum: `ignored`, `interested`, `accepted`, or `rejected`; it is not marked required by the schema. |
| `createdAt`, `updatedAt` | Date | Added and maintained by Mongoose timestamps. |

A pre-save hook rejects requests where `fromUserId` and `toUserId` are the same
user. The API accepts `interested` or `ignored` when creating a request; the
recipient can change an `interested` request to `accepted` or `rejected`.

## Indexes

| Collection | Index | Source | Purpose / notes |
| --- | --- | --- | --- |
| `users` | `{ _id: 1 }` | MongoDB | Automatically created primary-key index. |
| `users` | `{ email: 1 }` (unique) | `unique: true` on the schema field | Enforces email uniqueness at the database index level. |
| `connectionrequests` | `{ _id: 1 }` | MongoDB | Automatically created primary-key index. |
| `connectionrequests` | `{ fromUserId: 1, toUserId: 1 }` | Explicit schema index | Supports queries by sender and exact sender/recipient pair. It is not unique. |

The application also queries requests by recipient and status, by sender and
status, and by either participant. If those queries become slow, inspect
production query plans and workload before considering additional indexes,
such as `{ toUserId: 1, status: 1 }`. Additional indexes consume storage and
increase write costs; none beyond the table above are currently defined in the
schema.

## Access patterns

- **Profile and authentication:** find a user by unique email during login or
  password change; retrieve a user by `_id` after JWT authentication.
- **Feed:** find all requests involving the current user, hide both users from
  each such pair, then return other profiles with pagination. The feed
  projection omits the password.
- **Received/sent requests:** query `connectionrequests` by recipient/sender
  and `status: "interested"`; populate the other user's public profile fields.
- **Connections:** find requests with `status: "accepted"` where the current
  user is either participant; populate both users and return the other user.
- **Review:** find a pending request by `_id`, recipient, and
  `status: "interested"`, then update its status.

## Integrity and implementation notes

- The application checks for an existing request in either direction before
  inserting one. The compound index is not unique, so concurrent requests can
  still create duplicates; the check and insert are not an atomic uniqueness
  guarantee.
- Ignored requests are stored as documents. The feed currently excludes users
  associated with any request document, regardless of status.
- Mongoose references document relationships, but do not by themselves enforce
  foreign-key or cascade-delete behavior. Removing a user does not
  automatically remove their connection requests.
- Schema `unique` options rely on MongoDB indexes being created successfully;
  they are not ordinary Mongoose validators.
- Collections are defined through Mongoose schemas only. There are no separate
  database migration scripts or MongoDB collection validators in this
  repository.

## Example documents

Illustrative only; IDs and password hashes are placeholders.

```javascript
{
  _id: ObjectId("..."),
  firstName: "Ada",
  lastName: "Lovelace",
  email: "ada@example.com",
  age: 36,
  gender: "Female",
  password: "<bcrypt hash>",
  photoUrl: "https://example.com/ada.png",
  about: "Developer",
  skills: ["JavaScript", "Node.js"],
  createdAt: ISODate("2026-01-01T00:00:00Z"),
  updatedAt: ISODate("2026-01-01T00:00:00Z")
}
```

```javascript
{
  _id: ObjectId("..."),
  fromUserId: ObjectId("..."),
  toUserId: ObjectId("..."),
  status: "interested",
  createdAt: ISODate("2026-01-01T00:00:00Z"),
  updatedAt: ISODate("2026-01-01T00:00:00Z")
}
```

See the [API documentation](API.md) for the routes that read and modify these
documents, and the [architecture guide](ARCHITECTURE.md) for the application
component overview.
