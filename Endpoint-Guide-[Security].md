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

The Security endpoints for the Neatly backend API manage user authentication and session handling. This includes logging in, refreshing tokens, selecting households, and logging out. These features ensure secure access to the API, allowing users to maintain active sessions and switch contexts as needed for a seamless experience.

## Endpoints

This section details the available endpoints for security operations. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body details (if any), and possible HTTP responses.

### 1. Login

- **Description**: Authenticates a user with their credentials and issues access and refresh tokens, which are set as HTTP-only cookies.
- **Authentication**: No authentication required; this endpoint is used to initiate a login session.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: The request should be sent with `Content-Type: application/x-www-form-urlencoded` containing form data fields. No JSON body is used. The required fields are:
  - `username`: The user's username.
  - `password`: The user's password.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Successful login; tokens are set in cookies. |
  | 401  | Unauthorized  | Invalid credentials provided. |

### 2. Select Household

- **Description**: Allows an authenticated user to select a specific household, updating the session with a new access token that includes the household context.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body required; the household ID is provided as a path parameter.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household selected successfully; new token is set in cookies. |
  | 403  | Forbidden     | User is not a member of the specified household. |
  | 404  | Not Found     | The specified household does not exist. |

### 3. Refresh Token

- **Description**: Refreshes the access token using a valid refresh token, ensuring the session remains active without requiring re-authentication.
- **Authentication**: Requires a valid refresh token to be present in the request cookies.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body required; the refresh token is retrieved from cookies.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Token refreshed successfully; new access token is set in cookies. |
  | 401  | Unauthorized  | Refresh token is missing, invalid, or the user does not exist. |

### 4. Logout

- **Description**: Ends the user's session by clearing the access and refresh tokens from the cookies.
- **Authentication**: No explicit authentication required, but the endpoint assumes tokens are set in cookies for proper functionality.
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body required.
- **HTTP responses**:

  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | User logged out successfully; tokens are cleared. |

## Error Handling

When using the Security endpoints, common errors may occur due to authentication issues or invalid inputs. Here are some frequent error codes and troubleshooting steps:

- **401 Unauthorized**: This typically indicates invalid credentials or missing tokens. Check that usernames and passwords are correct for login, or ensure a valid refresh token is present for token refresh operations. Verify that cookies are not blocked or expired in the browser.
  
- **403 Forbidden**: Often related to access restrictions, such as attempting to select a household without membership. Confirm the user's permissions and ensure they are part of the intended household.

- **404 Not Found**: This error occurs when a resource, like a household, does not exist. Double-check the provided IDs and ensure they are valid and correctly formatted.

Always handle responses programmatically by checking status codes and reviewing the response details for specific error messages. If issues persist, ensure the client is sending requests with the correct HTTP methods and content types.

## Tips and Tricks

To make the most of the Security endpoints, consider the following best practices:

- **Session Management**: After logging in, store session information securely on the client side, but rely on HTTP-only cookies for token storage to reduce exposure to XSS attacks.
  
- **Token Refreshing**: Implement automatic token refresh mechanisms in your application to handle expiring access tokens seamlessly, improving user experience without frequent re-logins.
  
- **Household Selection**: Use the select household endpoint strategically when applications require context-specific data, ensuring that users switch households only when necessary to avoid unnecessary token updates.
  
- **Error Resilience**: Build retry logic for authentication-related calls, but avoid excessive retries to prevent rate limiting or account lockouts. Log errors on the client side for easier debugging.
  
- **Security Hygiene**: Always use HTTPS in production to encrypt data in transit, and handle sensitive operations like password entry with care to protect user privacy.