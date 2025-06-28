This guide provides detailed instructions for using the **Authentication** endpoints of the Neatly backend API. These endpoints allow users to authenticate and manage their session by obtaining a JWT token and selecting a household for household-specific operations. All endpoints are part of the security module and are essential for accessing protected resources.

## Base URL
The base URL for all authentication-related endpoints is `/security`.

## Endpoints

### 1. Login
- **Endpoint**: `POST /security/token`
- **Description**: Authenticate a user with their username and password to obtain a JWT token. This token is required for accessing protected endpoints.
- **Request Body** (form-data):
  ```
  username: string
  password: string
  ```
- **Response**: Returns an access token and token type.
  ```json
  {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer"
  }
  ```
- **Status Codes**:
  - `200 OK`: Authentication successful, token returned.
  - `401 Unauthorized`: Invalid username or password.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/security/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=john_doe&password=securepassword123"
  ```

### 2. Select Household
- **Endpoint**: `POST /security/select-household/{household_id}`
- **Description**: Select a household for the authenticated user and generate a new JWT token that includes the household ID. This is required for household-specific operations (e.g., managing events or tasks).
- **Request Parameters**:
  - `household_id` (path, integer): The ID of the household to select.
- **Request Headers**:
  - `Authorization: Bearer <token>`: The JWT token obtained from the login endpoint.
- **Response**: Returns a new access token with the selected household ID.
  ```json
  {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer"
  }
  ```
- **Status Codes**:
  - `200 OK`: Household selected successfully, new token returned.
  - `403 Forbidden`: User is not a member of the specified household.
  - `404 Not Found`: Household not found.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/security/select-household/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful (token returned). |
| `401 Unauthorized` | Invalid username or password during login. |
| `403 Forbidden` | User is not a member of the specified household. |
| `404 Not Found` | Household not found. |

## Notes
- The `/security/token` endpoint uses form-data for username and password, not JSON.
- The JWT token from the login endpoint must be included in the `Authorization` header as `Bearer <token>` for the select-household endpoint and other protected endpoints.
- The select-household endpoint generates a new token that includes the `household_id`, which is required for endpoints that operate within a household context (e.g., events, tasks).
- Tokens are JWTs and should be stored securely on the client side. They have a limited lifespan, after which a new token must be obtained via the login endpoint.
- For further details on other endpoints, refer to the respective API guides (e.g., [Member Endpoint Guide](Member_Endpoint_Guide.md), [Event Endpoint Guide](Event_Endpoint_Guide.md)).

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).