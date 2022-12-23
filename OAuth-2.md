# OAuth2

The server implements the [OAuth2](https://www.rfc-editor.org/rfc/rfc6749) specification. The following authorization grant flows are implemented:

- Authorization Code Grant
- Implicit Grant
- Client Credentials Grant

## Endpoints

The following endpoints are implemented

Endpoint | Functionality
--- | ---
`GET /api/oauth2/authorize` | OAuth2 Authorization endpoint
`POST /api/oauth2/token` | OAuth2 Token endpoint
`POST /api/oauth2/client` | Register a new client
