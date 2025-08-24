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
Based on the last 3 commits that modified the Security API files, here is a summary of changes affecting API usage:

- **August 24, 2025**:
  - Added inclusion of active household ID in access tokens for login and refresh endpoints, allowing household context in token data.
  - Updated the select household endpoint to persist the household selection, ensuring it is saved for future requests. **Breaking Change:** Clients may need to update code to handle the new token structure if parsing token contents.
  - Improved endpoint descriptions for clarity in documentation.

- **August 8, 2025**:
  - Changed cookie security settings to depend on the environment, affecting how tokens are handled in production vs. development.

- **August 3, 2025**:
  - Added trailing slashes to all endpoint paths (e.g., /login/ instead of /login). **Breaking Change:** Frontend applications must update URLs to include trailing slashes to maintain compatibility and avoid errors.

## Overview
The Security endpoints manage user authentication, session management, and household/member selection for the Neatly backend API. This feature ensures secure access to user-specific data, handles token-based authentication, and supports household contexts, providing a robust foundation for personalized experiences. By using HTTP-only cookies for tokens, it enhances security against common web vulnerabilities.

## Endpoints

### 1. Login
- **Description**: Authenticates a user with username and password, issuing access and refresh tokens stored in HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login/
  ```
- **Request Body**: The request is sent as form data, not JSON. It requires the following fields:
  - username: String, required.
  - password: String, required.
  Reason: Form data is used for security reasons, as it is standard for password-based authentication.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Login successful, tokens set in cookies. |
  | 401  | Unauthorized  | Invalid credentials provided. |

### 2. Check Login
- **Description**: Verifies if the user is logged in by validating the access token and returns the member ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check/
  ```
- **Request Body**: No request body is needed, as this endpoint only checks the existing access token in cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | User is logged in, returns member ID. |
  | 401  | Unauthorized  | Access token is missing or invalid. |

### 3. Check Login and Household
- **Description**: Verifies if the user is logged in and has a household selected, returning the household ID if valid.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household/
  ```
- **Request Body**: No request body is needed, as this endpoint relies on the access token in cookies for validation.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | User is logged in with a household selected, returns household ID. |
  | 401  | Unauthorized  | Access token is missing or invalid. |
  | 403  | Forbidden     | User is logged in but no household is selected. |

### 4. Select Household
- **Description**: Allows a logged-in user to select a household, updating the active household and issuing a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}/
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household selected successfully, new token set in cookies. |
  | 401  | Unauthorized  | Access token is missing or invalid. |
  | 403  | Forbidden     | User is not a member of the specified household. |
  | 404  | Not Found     | Household with the given ID does not exist. |

### 5. Select Member
- **Description**: Enables a logged-in user to select an acting member (e.g., for managing other members), requiring PIN verification if applicable, and issues a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}/
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {                 // Example request body for selecting a member
    "pin": "123456" // String, optional; required if the target member has a PIN set; must match the member's PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member selected successfully, new token set in cookies. |
  | 400  | Bad Request   | PIN is required but not provided, or invalid. |
  | 401  | Unauthorized  | Access token is missing or invalid. |
  | 403  | Forbidden     | User is not authorized to select this member (e.g., not in the same household or not a manager). |
  | 404  | Not Found     | Member with the given ID does not exist. |

### 6. Refresh Token
- **Description**: Refreshes the access token using the refresh token, issuing a new access token with updated expiration.
- **Authentication**: No authentication required, but a valid refresh token must be present in cookies.
- **HTTP Method and Path**:
  ```http
  POST /refresh/
  ```
- **Request Body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Token refreshed successfully, new access token set in cookies. |
  | 401  | Unauthorized  | Refresh token is missing, invalid, or user not found. |

### 7. Logout
- **Description**: Logs out the user by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required, but typically called when a user is logged in.
- **HTTP Method and Path**:
  ```http
  POST /logout/
  ```
- **Request Body**: No request body is needed, as the endpoint only clears cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Logout successful, tokens cleared. |

## Error Handling
Common errors when using Security endpoints include authentication failures and authorization issues. Here are troubleshooting steps:
- **401 Unauthorized**: Occurs when tokens are missing, expired, or invalid. Ensure the user is logged in and tokens are current. Refresh the token using the refresh endpoint or log in again.
- **403 Forbidden**: Happens when the user lacks permission, such as not being a household member or not having a household selected. Verify user membership and ensure a household is active before proceeding.
- **404 Not Found**: Indicates that a specified resource (e.g., household or member ID) does not exist. Check IDs for accuracy and ensure they are valid in the system.
- **400 Bad Request**: May occur with invalid input, like a missing PIN when required. Validate request data against endpoint requirements before sending.
Always handle token expiration by implementing automatic refresh logic in the client application to maintain seamless sessions.

## Tips and Tricks
- Use the refresh token endpoint proactively to extend session lifetime without requiring re-authentication, improving user experience.
- When handling household or member selection, cache the active IDs locally to reduce unnecessary API calls.
- Test endpoints in different environments (e.g., development vs. production) to account for cookie security settings that may affect behavior.
- Implement error catching in the client to gracefully handle common status codes like 401 or 403, providing user-friendly messages.
- For workflows involving multiple steps, such as logging in and then selecting a household, sequence requests logically to avoid authentication errors.