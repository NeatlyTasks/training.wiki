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

The Security API manages user authentication and session handling for the Neatly backend, ensuring secure access to services. It provides endpoints for logging in, selecting a household, refreshing tokens, and logging out, which helps maintain user privacy and data integrity. For detailed information on authentication mechanisms, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section lists the available endpoints for the Security API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body details (if applicable), and possible HTTP responses.

### 1. Login

- **Description**: Authenticate a user with their credentials and receive access and refresh tokens stored in HTTP-only cookies.
- **Authentication**: No authentication required, as this endpoint is used for initial login.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: No JSON request body is used. Instead, send the request as form data with the following fields:
  - `username`: The user's username (string, required).
  - `password`: The user's password (string, required).
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK           | Login successful, tokens set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided.        |

### 2. Select Household

- **Description**: Allow an authenticated user to select a specific household, updating the access token to include household context.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body is needed, as the household ID is provided in the path parameter.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK           | Household selected successfully.     |
  | 401  | Unauthorized | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | The specified household does not exist. |

### 3. Refresh Token

- **Description**: Refresh an expired access token using a valid refresh token, issuing a new access token.
- **Authentication**: Requires a valid refresh token, typically stored in cookies.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK           | Token refreshed successfully.        |
  | 401  | Unauthorized | Refresh token is missing or invalid. |

### 4. Logout

- **Description**: End the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required, but typically used when a user is logged in.
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body is needed.
- **HTTP responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK           | Logout successful, cookies cleared.  |

## Error Handling

Common errors when using the Security API include authentication failures and invalid requests. For 401 Unauthorized errors, ensure credentials are correct, tokens are valid, and cookies are properly set. For 403 Forbidden or 404 Not Found errors, verify that the user has the necessary permissions or that the requested resource exists. Troubleshooting steps include:
- Checking browser developer tools for cookie issues.
- Ensuring the request method and path are correct.
- Reviewing response details for specific error messages to guide corrections.
If issues persist, consult the [Security Guide](Endpoint-Guide-[Security]) for additional authentication best practices.

## Tips and Tricks

- Always handle tokens securely by relying on HTTP-only cookies to reduce exposure risks.
- Use HTTPS in production to encrypt data in transit and protect against interception.
- Test endpoints in a development environment first to familiarize with response behaviors.
- When implementing client-side logic, check for cookie presence before making authenticated requests to avoid unnecessary errors.
- Regularly rotate credentials and monitor for expired tokens to maintain security.