## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login](#1-login)
  - [2. Select Household](#2-select-household)
  - [3. Refresh Token](#3-refresh-token)
  - [4. Logout](#4-logout)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Security endpoints provide functionality for user authentication, session management, and household selection in the Neatly backend API. This helps ensure secure access to features, protecting user data and enabling seamless interactions. By using these endpoints, users can log in, manage their sessions, and select households to access shared resources.

For detailed authentication mechanisms, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for security-related operations. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login

- **Description**: Authenticate a user and obtain access and refresh tokens for subsequent API requests.
- **Authentication**: No authentication required, as this endpoint is used to log in.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: This endpoint uses form data instead of JSON for security reasons. The required fields are:
  - username: The user's username (required).
  - password: The user's password (required).
  Example form data submission:
  ```
  username=example_user&password=securepassword
  ```
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Login successful; tokens are set in cookies. |
  | 401  | Unauthorized  | Invalid credentials provided. |

### 2. Select Household

- **Description**: Allow an authenticated user to select a specific household, updating their session to include household-specific access.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body is needed, as the household ID is provided in the path.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household selected successfully; a new access token is set in cookies. |
  | 403  | Forbidden     | User is not a member of the specified household. |
  | 404  | Not Found     | The specified household does not exist. |

### 3. Refresh Token

- **Description**: Refresh an expired access token using a valid refresh token to maintain user sessions without re-authentication.
- **Authentication**: Requires a valid refresh token, typically provided via cookies.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body is needed, as authentication is handled via cookies.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Token refreshed successfully; a new access token is set in cookies. |
  | 401  | Unauthorized  | Refresh token is missing, invalid, or the user does not exist. |

### 4. Logout

- **Description**: End the user session by clearing authentication tokens, effectively logging out the user.
- **Authentication**: No authentication required, but the endpoint may rely on the presence of cookies to clear them.
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body is needed, as the endpoint only clears cookies.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Logout successful; authentication cookies are cleared. |

## Error Handling

Common errors when using the Security endpoints include authentication failures, invalid inputs, or resource not found issues. Here are some typical errors and troubleshooting steps:

- **401 Unauthorized**: This occurs when credentials are invalid, tokens are missing or expired, or refresh tokens are invalid. To troubleshoot, verify that the username and password are correct for login, ensure tokens are not expired, and check that cookies are properly set in the browser or client.
  
- **403 Forbidden**: This happens when a user attempts an action they are not authorized for, such as selecting a household they do not belong to. Ensure the user is a member of the household and review user permissions.

- **404 Not Found**: This error is raised when a specified resource, like a household ID, does not exist. Confirm that the ID is correct and exists in the system.

Always handle errors gracefully in your application by checking response codes and providing user-friendly messages. If issues persist, review the authentication flow and ensure all required steps (e.g., logging in first) are completed.

## Tips and Tricks

- **Session Management**: After logging in, store the access and refresh tokens securely in HTTP-only cookies, as they are set by the API. Avoid manual handling of tokens in client-side code to reduce security risks.

- **Token Refresh Strategy**: Implement automatic token refresh in your application when an access token expires. Monitor for 401 errors and trigger a refresh request to the /refresh endpoint before retrying the original request.

- **Household Selection Best Practices**: Always select a household after login if your application requires household-specific data. This ensures that subsequent requests include the correct context.

- **Logout Handling**: Use the logout endpoint to clear sessions cleanly, especially in multi-user environments, to prevent unauthorized access.

- **Testing Endpoints**: When testing, use tools like curl or Postman. For endpoints requiring authentication, first call the login endpoint to obtain tokens, then include them in subsequent requests via cookies.

- **Security Considerations**: Always use HTTPS in production to encrypt data in transit. Avoid hardcoding credentials and handle errors to avoid exposing sensitive information in responses.