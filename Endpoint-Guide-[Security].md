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

The Security endpoints for the Neatly backend API handle user authentication, token management, and household selection. This ensures secure access to user data and features, providing a safe way to manage sessions and permissions. By using these endpoints, users can log in, refresh tokens, select households, and log out, enhancing the overall security and usability of the application. For more details on authentication, see the [Authentication Guide].

## Endpoints

This section lists the available endpoints for security operations. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body details (if applicable), and possible HTTP responses.

### 1. Login

- **Description**: Authenticate a user and obtain access and refresh tokens, which are set as cookies for subsequent requests.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/token
  ```
- **Request Body**: The request should be sent with form data containing the following fields:
  - username: string, required - The username of the user. Example: "example_user".
  - password: string, required - The password of the user. Example: "securepassword".
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login, tokens are set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Select Household

- **Description**: Select a specific household for the authenticated user, updating the access token to include the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request Body**: No request body is required.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful household selection, new token is set in cookies. |
  | 404  | Not Found    | Household not found. |
  | 403  | Forbidden    | User is not a member of the household. |
  | 401  | Unauthorized | User is not authenticated. |

### 3. Refresh Token

- **Description**: Refresh the access token using a valid refresh token, ensuring continued access without re-logging in.
- **Authentication**: Authentication is handled via a valid refresh token cookie; no additional authentication is required in the request.
- **HTTP Method and Path**:
  ```http
  POST /security/refresh
  ```
- **Request Body**: No request body is required.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful token refresh, new access token is set in cookies. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or associated user not found. |

### 4. Logout

- **Description**: End the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/logout
  ```
- **Request Body**: No request body is required.
- **HTTP Responses**:

  | Code | Name | Description |
  |------|------|-------------|
  | 200  | OK   | Successful logout, tokens are cleared. |

## Error Handling

Common errors when using the Security endpoints include authentication failures, invalid inputs, or resource not found issues. For example:

- **401 Unauthorized**: This often occurs due to incorrect credentials or missing/invalid tokens. Troubleshoot by verifying user credentials, ensuring cookies are properly set, or refreshing the token if expired.
- **403 Forbidden**: Typically indicates a permission issue, such as attempting to access a household without membership. Check user roles and ensure the correct household ID is used.
- **404 Not Found**: This error may arise if a specified resource, like a household, does not exist. Confirm the ID is correct and exists in the system.

To handle errors effectively, always check the response status code and description. Implement retry logic for transient issues, and log error details for debugging. If persistent issues occur, refer to the authentication guide for additional context.

## Tips and Tricks

- Use the login endpoint to initiate sessions and ensure tokens are stored securely, as they are set as HTTP-only cookies.
- Refresh tokens automatically when access is denied due to expiration to maintain a seamless user experience.
- Call the select household endpoint after login if household-specific features are needed, and handle any authentication errors gracefully.
- For logout, ensure it is called when ending a session to clear sensitive data from cookies.
- Monitor token expiration times and implement client-side checks to prompt users for re-authentication when necessary, improving security and usability.