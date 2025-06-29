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
The Security endpoints manage user authentication and session handling for the Neatly backend API. This includes processes for logging in, selecting a household, refreshing tokens, and logging out, which help ensure secure access to user data and maintain session integrity. For detailed information on authentication mechanisms, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for security operations. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login
- **Description**: Authenticates a user with their credentials and issues access and refresh tokens, which are set as cookies for secure session management.
- **Authentication**: No authentication required, as this endpoint is used for initial login.
- **HTTP Method and Path**:
  ```http
  POST /security/token
  ```
- **Request Body**: This endpoint does not use a JSON request body. Instead, it expects form data with the following fields:
  - username: The user's username.
  - password: The user's password.
  Both fields are required for authentication.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with tokens set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Select Household
- **Description**: Allows an authenticated user to select a specific household, updating the access token to include household information for scoped access.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household successfully selected with updated token in cookies. |
  | 403  | Forbidden    | User is not a member of the specified household. |
  | 404  | Not Found    | The specified household does not exist. |

### 3. Refresh Token
- **Description**: Refreshes an expired access token using a valid refresh token, ensuring continued session validity without re-authentication.
- **Authentication**: No explicit authentication dependency, but requires a valid refresh token to be present in the request cookies.
- **HTTP Method and Path**:
  ```http
  POST /security/refresh
  ```
- **Request Body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token successfully refreshed with new access token in cookies. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or associated user not found. |

### 4. Logout
- **Description**: Ends the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No explicit authentication dependency, but it is intended for use when a user is logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/logout
  ```
- **Request Body**: No request body is needed, as the endpoint operates on existing cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User successfully logged out with tokens cleared. |

## Error Handling
When using the Security endpoints, common errors may occur due to authentication issues, invalid inputs, or missing resources. Here are some frequent error codes and troubleshooting steps:

- **401 Unauthorized**: This typically indicates invalid credentials or missing tokens. To troubleshoot, verify that usernames and passwords are correct, ensure tokens are not expired, and check that cookies are properly set in the request.
- **403 Forbidden**: Often results from insufficient permissions, such as attempting to access a household without membership. Confirm user roles and ensure the correct household ID is used.
- **404 Not Found**: This error suggests that a requested resource, like a household, does not exist. Double-check the provided IDs and ensure they are valid within the system.
- General troubleshooting: Always inspect response details for specific error messages, use tools like Postman or curl to test requests, and ensure that the API is accessed over a secure connection if required.

## Tips and Tricks
- Use the Login endpoint as the starting point for all sessions to ensure proper token setup.
- Monitor token expiration and use the Refresh Token endpoint proactively to maintain access without interrupting user experience.
- After selecting a household, subsequent requests may require the updated token, so handle cookie updates carefully in your application.
- For logout, call the endpoint when ending a session to clear tokens and enhance security, especially in shared or public environments.
- Test endpoints in a development environment first to understand cookie handling, as tokens are managed via HTTP-only cookies for security.