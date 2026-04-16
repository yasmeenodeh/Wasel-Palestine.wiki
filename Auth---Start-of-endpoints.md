## API Endpoints

Base URL:

- `http://localhost:3000/api/v1`

Swagger:

- `http://localhost:3000/api/docs`

Common headers:

Public JSON header:

```json
{
  "Content-Type": "application/json"
}
````

Protected JSON header:

```json
{
  "Authorization": "Bearer <access_token>",
  "Content-Type": "application/json"
}
```

Role rules:

* `admin`: full administrative access
* `moderator`: moderation and incident management access
* `citizen`: report submission, voting, subscriptions, and read access

### Auth

#### `POST http://localhost:3000/api/v1/auth/register`

```json
{
  "fullName": "Yasmeen Vision",
  "username": "yasmeen_vision",
  "email": "yasmeen.vision@wasel.ps",
  "password": "StrongPass1",
  "role": "citizen"
}
```

#### `POST http://localhost:3000/api/v1/auth/login`

```json
{
  "identifier": "amal_admin",
  "password": "StrongPass1"
}
```

#### `POST http://localhost:3000/api/v1/auth/refresh`

```json
{
  "refreshToken": "<refresh_token>"
}
```

#### `POST http://localhost:3000/api/v1/auth/logout`

```json
{
  "refreshToken": "<refresh_token>"
}
```

#### `GET http://localhost:3000/api/v1/auth/me`

```json
{
  "Authorization": "Bearer <access_token>",
  "Content-Type": "application/json"
}
```
Body:
* no body
