# Configuring the Dispatcher
The Dispatcher can be configured using environment variables. These variables can be set directly in your shell or defined in a `.env` file for convenience.
Below are the key settings that can be adjusted to tailor the Dispatcher's behavior to your needs. 

| Environment Variable     | Description                                                        | Values                        | Default Value     |
| ------------------------ | ------------------------------------------------------------------ | ----------------------------- | ----------------- |
| **General Settings**     |                                                                    |                               |                   |
| `APP_NAME`               | The name of the application.                                       | Text                          | APEx Dispatch API |
| `APP_DESCRIPTION`        | A brief description of the application.                            | Text                          | ""                |
| `APP_ENV`                | The environment in which the application is running                | `development` /  `production` | development       |
| `CORS_ALLOWED_ORIGINS`   | Comma-separated list of allowed origins for CORS.                  | Text                          | ""                |
| **Database Settings**    |                                                                    |                               |                   |
| `DATABASE_URL`           | The database connection URL.                                       | Text                          | ""                |
| **Keycloak Settings**    |                                                                    |                               |                   |
| `KEYCLOAK_HOST`          | The hostname and protocol of the Keycloak server.                  | Text                          | http://localhost  |
| `KEYCLOAK_REALM`         | The Keycloak realm to use for authentication.                      | Text                          | ""                |
| `KEYCLOAK_CLIENT_ID`     | The client ID registered in Keycloak.                              | Text                          | ""                |
| `KEYCLOAK_CLIENT_SECRET` | The client secret for the Keycloak client.                         | Text                          | ""                |
| **Backend Settings**     |                                                                    |                               |                   |
| `BACKENDS`               | JSON string defining the configuration for the supported backends. | JSON                          | `{}`              |


## Backend Configuration
The `BACKENDS` environment variable allows you to specify the configuration for multiple backends, to support within the Dispatcher API in JSON format.
Here is an example of how to structure this configuration:  

```json
{
  "https://openeo.client-credentials.example": {
    "auth_method": "CLIENT_CREDENTIALS",
    "client_credentials": "oidc_provider/client_id/client_secret"
  },
  "https://openeo.brokered.example": {
    "auth_method": "USER_CREDENTIALS",
    "exchange_method": "identity_brokering",
    "token_provider": "backend"
  },
  "https://openeo.delegated.example": {
    "auth_method": "USER_CREDENTIALS",
    "exchange_method": "trusted_token_delegation",
    "token_url": "https://identity.example/realms/apex/protocol/openid-connect/token",
    "client_id": "apex-dispatch-api",
    "client_secret": "replace-with-client-secret",
    "subject_issuer": "https://issuer.example",
    "audience": "openeo-backend"
  }
}
```
Each backend is configured by including a new key based on the backend URL. For each provided URL, the specific backend configuration can include the following fields:

- `auth_method`: The authentication method to use for the backend. This value can either be `USER_CREDENTIALS` or `CLIENT_CREDENTIALS`. The default value is set to `USER_CREDENTIALS`.
- `client_credentials`: The client credentials for authenticating with the backend. This is required if the `auth_method` is set to `CLIENT_CREDENTIALS`. It is a single string in the format `oidc_provider/client_id/client_secret` that should be split into its components when used.
- `exchange_method`: The token exchange flow for `USER_CREDENTIALS`: `identity_brokering` (the default) or `trusted_token_delegation`.
- `token_provider`: For `identity_brokering`, the OIDC identity-provider alias used to exchange the incoming token for a backend token. For example, with a Keycloak alias `backend-idp`, set this to `backend-idp`.
- `token_url`: The identity provider's token endpoint used by `trusted_token_delegation`. This field and `client_id` are required for that flow.
- `client_id`, `client_secret`, `subject_issuer`, and `audience`: Values sent to the token endpoint as part of the trusted token delegation request. Set them to the values required by the identity provider's delegation configuration.
- Trusted token delegation does not link existing accounts. If a user already has an account on the platform that is not linked to the APEx identity provider, Keycloak returns `User already exists` and the Dispatcher asks the user to link both accounts.
- `token_prefix`: An optional prefix to be added to the token when authenticating (e.g., "CDSE"). The prefix is required by some backends to identify the token type. This will be prepended to the exchanged token when authenticating with the backend.

## Backend Configuration in Kubernetes
For Kubernetes deployments, backend configuration should be supplied through a Kubernetes Secret, not the application ConfigMap. The Helm deployment maps the Secret's `APEX_BACKENDS` key to the `BACKENDS` environment variable expected by the application. The local deployment script reads `BACKENDS` from `.env` and stores it under `APEX_BACKENDS`; it also accepts the legacy `.env` name `OPENEO_BACKENDS`. Existing Secrets must use the `APEX_BACKENDS` data key.

## Example Configuration
Here is an example of setting the environment variables in a `.env` file:

```env
# General Settings
APP_NAME="APEx Dispatch API"
APP_DESCRIPTION="APEx Dispatch Service API to run jobs and upscaling tasks"
APP_ENV=development

CORS_ALLOWED_ORIGINS=http://localhost:5173

# Database Settings
DATABASE_URL=sqlite:///:memory:

# Keycloak Settings
KEYCLOAK_HOST=http://localhost
KEYCLOAK_REALM=apex
KEYCLOAK_CLIENT_ID=apex-client-id
KEYCLOAK_CLIENT_SECRET=apex-client-secret


BACKENDS='{"https://openeo.delegated.example":{"auth_method":"USER_CREDENTIALS","exchange_method":"trusted_token_delegation","token_url":"https://identity.example/realms/apex/protocol/openid-connect/token","client_id":"apex-dispatch-api","client_secret":"replace-with-client-secret","subject_issuer":"https://issuer.example","audience":"openeo-backend"}}'
```