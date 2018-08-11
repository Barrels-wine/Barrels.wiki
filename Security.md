## Security API

### `login` - POST

Allow user to send their credentials and get an authentication token in return.
Returns 200 if everything went well, 401 otherwise.

Expected body format:

```
{
    "username": "username",
    "password": "password",
}
```

Response format:

```
{
    "email": "user@email.com",
    "username": "username",
    "token": "token",
}
```

The token is a JWT token and can be decoded and contains the following claims:

- iat: issue timestamp (in seconds)
- exp: expiration timestamp (in seconds)
- email: user email
- username: username
- id: user id

It is signed using SHA256.
