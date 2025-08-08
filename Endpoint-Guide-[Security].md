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
The following summarizes key changes to the Security API based on the last three commits that affected the API and schema files. Changes are presented in reverse chronological order, focusing on impacts to endpoint usage, such as modifications to paths, schemas, or behaviors.

- **August 3, 2025**:
  - **Breaking Change:** Endpoints now require trailing slashes in their paths (e.g., /login/ instead of /login). Clients must update their requests to avoid 404 errors.
  - Updated endpoint paths for consistency, ensuring all security endpoints follow a standardized format.

- **July 22, 2025**:
  - **Breaking Change:** The /login/check and /login/check-household endpoints changed their response format from a 204 No Content status to returning JSON data with the member ID or household ID. Clients need to update their code to parse the JSON response.
  - Added response models to improve data structure for login check endpoints.

- **July 13, 2025**:
  - Added new endpoints /login/check and /login/check-household to allow users to verify their login status and household selection.

## Overview
The Security endpoints manage user authentication and session handling for the Neatly backend API. This includes logging in, verifying authentication status, selecting households or members, refreshing tokens, and logging out. These features ensure secure access to other API resources, enhancing data protection and user privacy by using token-based authentication.

## Endpoints

### 1. Login
- **Description**: Authenticates a user with their credentials and issues access and refresh tokens stored in HTTP-only cookies. This endpoint is used to start a user session.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login/
  ```
- **Request Body**: This endpoint uses form data instead of JSON. The form should include the username and password fields. If using a JSON-based client, ensure it sends data as `application/x-www-form-urlencoded`.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with a message confirming authentication. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Check Login
- **Description**: Verifies if the user is logged in by checking the validity of the access token. Returns the member ID if authenticated.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check/
  ```
- **Request Body**: No request body is needed as this endpoint relies on the access token in cookies for authentication.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Returns the member ID if the user is authenticated. |
  | 401  | Unauthorized | Access token is missing or invalid. |

### 3. Check Login and Household
- **Description**: Verifies if the user is logged in and has a household selected. Returns the household ID if both conditions are met.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household/
  ```
- **Request Body**: No request body is needed as this endpoint relies on the access token in cookies, which must include household information.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Returns the household ID if authenticated and a household is selected. |
  | 401  | Unauthorized | Access token is missing or invalid. |
  | 403  | Forbidden    | User is authenticated but no household is selected or the household ID is invalid. |

### 4. Select Household
- **Description**: Allows a logged-in user to select a specific household, updating the access token to include the household ID. This is typically used after login to associate the session with a household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}/
  ```
- **Request Body**: No request body is required. The household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful household selection with a confirmation message. |
  | 401  | Unauthorized | User is not logged in. |
  | 403  | Forbidden    | User is not a member of the specified household. |
  | 404  | Not Found    | The specified household does not exist. |

### 5. Select Member
- **Description**: Enables a logged-in user to select an acting member (e.g., for delegation), requiring verification such as a PIN if set. A new access token is issued with the active member ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "pin": "123456"  // Optional: The PIN for the target member; required if the member has a PIN set
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful member selection with a confirmation message. |
  | 400  | Bad Request  | PIN is required but not provided, or invalid. |
  | 401  | Unauthorized | User is not logged in or token is invalid. |
  | 403  | Forbidden    | User is not authorized to select the member (e.g., not in the same household or not a manager). |
  | 404  | Not Found    | The specified member does not exist. |

### 6. Refresh Token
- **Description**: Refreshes the access token using a valid refresh token, extending the session without requiring re-authentication.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /refresh/
  ```
- **Request Body**: No request body is needed as the refresh token is expected in the cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful token refresh with a confirmation message. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or the user does not exist. |

### 7. Logout
- **Description**: Ends the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /logout/
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful logout with a confirmation message. |
  | 401  | Unauthorized | If cookies are invalid, though this endpoint can be called without authentication. |

## Error Handling
When using the Security endpoints, common errors may occur due to authentication issues or invalid inputs. Here are some typical scenarios and troubleshooting steps:
- **401 Unauthorized**: This often indicates missing or invalid tokens. Ensure the user is logged in and cookies are properly set. Check for token expiration and use the refresh endpoint if available.
- **403 Forbidden**: Occurs when the user lacks permission, such as not being part of a household or attempting to select an unauthorized member. Verify user membership and household selection before making requests.
- **404 Not Found**: Happens if a specified resource (e.g., household or member) does not exist. Confirm IDs are correct and exist in the system.
- **400 Bad Request**: Typically due to missing required fields, like a PIN when needed. Review the request body and ensure all constraints are met.
- For persistent issues, inspect cookie settings in the browser or client, as tokens are stored in HTTP-only cookies. If errors persist, retry the login process to reissue tokens.

## Tips and Tricks
- Always handle token expiration gracefully by implementing automatic refresh logic using the /refresh/ endpoint to maintain seamless user sessions.
- When building clients, store and manage cookies correctly, as the API uses HTTP-only cookies for security; avoid manual token handling in frontend code.
- For endpoints requiring household or member selection, ensure the user flow includes checking login status first to avoid unnecessary errors.
- Test endpoints in a development environment to understand cookie behavior, especially when switching between households or members.
- Use the check endpoints (/login/check/ and /login/check-household/) to validate user state before performing actions that depend on authentication.