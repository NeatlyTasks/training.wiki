## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login](#1-login)
  - [2. Check Login](#2-check-login)
  - [3. Check Login and Household](#3-check-login-and-household)
  - [4. Select Household](#4-select-household)
  - [5. Select Member](#5-select-member)
  - [6. Refresh Token](#6-refresh-token)
  - [7. Logout](#7-logout)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Security API based on the last three commits that affected the endpoints or related schemas. Changes are presented in reverse chronological order, focusing on user-facing impacts.

- **August 08, 2025**:
  - Updated cookie security settings for authentication endpoints to automatically adapt based on the environment, improving handling of secure connections without altering API functionality.

- **August 03, 2025**:
  - **Breaking Change:** Updated all security endpoint paths to include trailing slashes (e.g., changed from /login to /login/). This requires updates to client applications to use the new path formats.

- **July 22, 2025**:
  - **Breaking Change:** Modified the response format for the /login/check and /login/check-household endpoints to return JSON data instead of a 204 No Content status. Clients must now parse JSON responses containing IDs, rather than handling no-content responses.

## Overview
The Security endpoints manage user authentication, session verification, and context selection for the Neatly backend API. They provide a secure way to handle login, token management, and household or member selection, ensuring that users can access personalized features while maintaining data privacy and integrity.

## Endpoints
This section details the available endpoints for the Security API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body details (if applicable), and a table of possible HTTP responses.

### 1. Login
- **Description**: Authenticate a user with credentials and issue access and refresh tokens, which are set as HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login/
  ```
- **Request Body**: The request is sent as form data, not JSON. Use HTTP POST with form data containing the following fields:
  - username: The user's username (required).
  - password: The user's password (required).
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with tokens set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Check Login
- **Description**: Verify if the user is logged in by checking the access token, returning the member's ID if authenticated.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check/
  ```
- **Request Body**: No request body is needed, as this endpoint uses the access token from cookies for verification.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User is logged in; returns member ID in the response. |
  | 401  | Unauthorized | Access token is missing, invalid, or expired. |

### 3. Check Login and Household
- **Description**: Verify if the user is logged in and has a household selected, returning the household ID if both conditions are met.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household/
  ```
- **Request Body**: No request body is needed, as this endpoint uses the access token from cookies for verification.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User is logged in and has a household selected; returns household ID in the response. |
  | 401  | Unauthorized | Access token is missing, invalid, or expired. |
  | 403  | Forbidden    | User is logged in but no household is selected or the household ID is invalid. |

### 4. Select Household
- **Description**: Allow a logged-in user to select a specific household, updating the access token to include the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household selected successfully; new access token set in cookies. |
  | 401  | Unauthorized | Access token is missing, invalid, or expired. |
  | 403  | Forbidden    | User is not a member of the specified household. |
  | 404  | Not Found    | The specified household does not exist. |

### 5. Select Member
- **Description**: Allow a logged-in user to select an acting member (e.g., for delegation), requiring PIN verification if set, and issue a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}/
  ```
- **Request Body**: JSON request body with optional fields. Example:
  ```jsonc
  {                 // Example request body
    "pin": "123456" // Optional; string, required if the target member has a PIN set; must match the member's PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Member selected successfully; new access token set in cookies. |
  | 400  | Bad Request  | PIN is required but not provided, or invalid. |
  | 401  | Unauthorized | Access token is missing, invalid, or expired. |
  | 403  | Forbidden    | User is not authorized to select the specified member (e.g., not in the same household or not a managed member). |
  | 404  | Not Found    | The specified member does not exist. |

### 6. Refresh Token
- **Description**: Refresh the access token using the refresh token, issuing a new access token without requiring re-authentication.
- **Authentication**: No authentication required, but the refresh token must be present in cookies.
- **HTTP Method and Path**:
  ```http
  POST /refresh/
  ```
- **Request Body**: No request body is needed, as this endpoint uses the refresh token from cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token refreshed successfully; new access token set in cookies. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or expired, or the user does not exist. |

### 7. Logout
- **Description**: Log out the user by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required, but it operates on the existing cookies.
- **HTTP Method and Path**:
  ```http
  POST /logout/
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Logout successful; tokens cleared from cookies. |

## Error Handling
Common errors when using the Security endpoints include authentication failures and authorization issues. Here are some typical scenarios and troubleshooting steps:

- **401 Unauthorized**: This often occurs due to invalid or missing tokens. Ensure that cookies are properly set after login and not expired. Check for correct credentials during login and consider refreshing the token if the access token has expired.
- **403 Forbidden**: Indicates a lack of permissions, such as attempting to select a household or member without proper membership. Verify that the user is part of the correct household and that all required conditions (e.g., household selection) are met before making the request.
- **404 Not Found**: Happens when a specified resource, like a household or member, does not exist. Confirm that the ID provided in the path is valid and exists in the system.
- **400 Bad Request**: Typically related to invalid input, such as a missing PIN when required. Review the request body for completeness and ensure all constraints are satisfied.

If errors persist, test the login and token refresh processes first, as they are foundational for other endpoints.

## Tips and Tricks
- Always verify the login status using the /login/check endpoint before performing actions that require authentication to avoid unnecessary errors.
- Use the refresh token endpoint proactively to handle token expiration, especially in long-running sessions, to maintain seamless access.
- When selecting households or members, ensure the user context is correctly set to prevent 403 errors; this is crucial for features involving shared data.
- Handle cookie-based authentication carefully in client applications, ensuring that cookies are sent with each request and that the same-site policy is respected for security.
- For debugging, start with simple endpoints like login and logout to confirm that cookie management is working correctly in your environment.