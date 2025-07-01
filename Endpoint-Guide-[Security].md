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

The Security endpoints for the Neatly backend API manage user authentication and session-related operations. This includes logging in, refreshing tokens, selecting a household, and logging out. These endpoints provide a secure way to handle user sessions, ensuring that access is controlled and sessions can be managed effectively.

## Endpoints

### 1. Login

- **Description**: Authenticates a user with their credentials and issues tokens for session management.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/token
  ```
- **Request Body**: The request should be sent as form data (not JSON) with the following fields. This is used because the endpoint expects username and password in a form-encoded format.
  - username: The user's username.
  - password: The user's password.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Successful login with tokens issued. |
  | 401  | Unauthorized  | Invalid credentials provided. |

### 2. Select Household

- **Description**: Allows an authenticated user to select a specific household, updating their session context.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request Body**: No request body is needed. The household ID is provided as a path parameter.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household selected successfully. |
  | 401  | Unauthorized  | User is not logged in. |
  | 403  | Forbidden     | User is not a member of the specified household. |
  | 404  | Not Found     | The specified household does not exist. |

### 3. Refresh Token

- **Description**: Refreshes the access token using a valid refresh token to maintain the user's session.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/refresh
  ```
- **Request Body**: No request body is needed. The refresh token is expected to be provided via cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Token refreshed successfully. |
  | 401  | Unauthorized  | Refresh token is missing, invalid, or the user was not found. |

### 4. Logout

- **Description**: Ends the user's session by clearing authentication tokens.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/logout
  ```
- **Request Body**: No request body is needed. The endpoint operates by clearing cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | User logged out successfully. |

## Error Handling

Common errors when using the Security endpoints include authentication failures and invalid inputs. For 401 Unauthorized errors, ensure that credentials are correct and that the user is logged in where required. For 403 Forbidden or 404 Not Found errors, verify that the household ID is valid and that the user has the appropriate permissions. Always check the response details for specific error messages, and handle token expiration by using the refresh endpoint promptly. If issues persist, review the request method and parameters to ensure they match the endpoint requirements.

## Tips and Tricks

- Use secure connections (HTTPS) when making requests to protect sensitive data like credentials and tokens.
- Handle cookies properly in your client application, as tokens are set and managed via HTTP-only cookies.
- Monitor session timeouts and refresh tokens proactively to avoid unexpected authentication errors.
- Test endpoints in a development environment first to understand response behaviors and error conditions.