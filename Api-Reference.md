# API reference

Below is the list of resources exposed by the api. All resources use JSON for both request and response.

All the API routes apart from `login` are secured and will return 401 error codes unless provided with a valid token. The token must be put in the Authorization header, like this `Authorization: Bearer <token>` where <token> is the JWT token provided by the API.

  - [Security](Security)
  - [References](References)
  - [Wines](Wines)
  - [Cellar](Cellar)
