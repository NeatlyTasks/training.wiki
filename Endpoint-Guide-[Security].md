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

The Security endpoints for the Neatly backend API manage user authentication and session handling. They enable secure login, household selection, token refresh, and logout, helping to protect user data and ensure controlled access to the API.

## Endpoints

This section details the available endpoints for security operations. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login

- **Description**: Authenticate a user and obtain access and refresh tokens, which are set as HTTP-only cookies.
- **Authentication**: No authentication required, as this endpoint is used for initial login.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: The request should be sent with form data (not JSON). Include the following fields:
  - username: The user's username (required).
  - password: The user's password (required).
- **HTTP responses**:

  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Login successful, access and refresh tokens set in cookies. |
  | 401  | Unauthorized    | Invalid credentials provided. |

### 2. Select Household

- **Description**: Select a specific household for the authenticated user and update the access token to include household information.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP responses**:

  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Household selected successfully, new access token set in cookie. |
  | 403  | Forbidden       | The user is not a member of the specified household. |
  | 404  | Not Found       | The specified household does not exist. |

### 3. Refresh Token

- **Description**: Refresh the access token using a valid refresh token, ensuring continued access without re-login.
- **Authentication**: Requires a valid refresh token to be present in the request cookies.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP responses**:

  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Token refreshed successfully, new access token set in cookie. |
  | 401  | Unauthorized    | Refresh token is missing, invalid, or the associated user was not found. |

### 4. Logout

- **Description**: End the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required, as this endpoint can be called to clear cookies regardless of login state.
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body is needed, as the endpoint only clears existing cookies.
- **HTTP responses**:

  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Logout successful, authentication cookies cleared. |

## Error Handling

When using the Security endpoints, common errors may occur due to authentication issues or invalid inputs. For example:

- **401 Unauthorized**: This typically indicates invalid credentials, missing tokens, or expired sessions. To troubleshoot, verify that usernames and passwords are correct, ensure tokens are not expired, and check that cookies are properly set in the request.
- **403 Forbidden**: Often related to access restrictions, such as attempting to select a household without membership. Confirm user permissions and ensure the correct household ID is used.
- **404 Not Found**: This error occurs when a resource, like a household, does not exist. Double-check the IDs provided in requests and ensure they correspond to valid entities.

Always review the response details for specific error messages, which can provide additional context. If errors persist, ensure that the client is handling cookies correctly, as tokens are stored there.

## Tips and Tricks

- **Session Management**: After logging in, store and handle cookies securely in your client application to maintain authentication. Avoid exposing token values in logs or client-side code.
- **Token Refresh Strategy**: Implement automatic token refresh before the access token expires to prevent session interruptions. Monitor response status codes to trigger refreshes when a 401 error is received.
- **Household Selection**: Use the Select Household endpoint after login if your application requires household-specific data. Ensure the household ID is valid to avoid unnecessary errors.
- **Best Practices**: Always use HTTPS in production to protect token transmission. Test endpoints with tools like curl or Postman, paying attention to cookie handling. For logout, call the endpoint explicitly to clear sessions, even if the user closes the application.