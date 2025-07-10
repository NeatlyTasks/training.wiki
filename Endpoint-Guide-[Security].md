## Overview

The Security endpoints manage user authentication, session handling, and context selection for the Neatly backend API. This includes logging in, refreshing tokens, selecting households or acting members, and logging out. These features ensure secure access to user-specific data, support automatic session management through cookies, and provide fine-grained control over user contexts.

## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login](#1-login)
  - [2. Select Household](#2-select-household)
  - [3. Select Member](#3-select-member)
  - [4. Refresh Token](#4-refresh-token)
  - [5. Logout](#5-logout)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Endpoints

### 1. Login

- **Description**: Authenticate a user with a username and password to obtain access and refresh tokens, which are stored in HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: The request should be sent with form data instead of JSON. The form data must include the following fields:
  - username: Required; the user's username (e.g., "user@example.com").
  - password: Required; the user's password (e.g., "securepassword").
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login; access and refresh tokens are set in cookies. |
  | 401  | Unauthorized | Invalid username or password. |

### 2. Select Household

- **Description**: Select a specific household for the authenticated user, updating the access token to include the household context for subsequent requests.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household selected successfully; new access token is set in cookie. |
  | 404  | Not Found    | The specified household does not exist. |
  | 403  | Forbidden    | The user is not a member of the specified household. |
  | 401  | Unauthorized | Invalid or missing authentication. |

### 3. Select Member

- **Description**: Select an acting member for the authenticated user, which may require providing a PIN for verification, and update the access token accordingly.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-member/{member_id}
  ```
- **Request body**: JSON object with the following attributes (if applicable):
  ```jsonc
  {
    "pin": "123456"  // Optional; required if the target member has a PIN set; must be a string matching the member's PIN
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Acting member selected successfully; new access token is set in cookie. |
  | 404  | Not Found    | The specified member does not exist. |
  | 403  | Forbidden    | Not authorized to select this member (e.g., not in the same household). |
  | 401  | Unauthorized | Invalid token or authentication failure. |
  | 400  | Bad Request  | PIN required but not provided, or invalid PIN. |

### 4. Refresh Token

- **Description**: Use the refresh token to obtain a new access token, extending the session without re-entering credentials.
- **Authentication**: Requires a valid refresh token to be present in cookies.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token refreshed successfully; new access token is set in cookie. |
  | 401  | Unauthorized | Refresh token missing, invalid, or user not found. |

### 5. Logout

- **Description**: End the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: Requires the user to be logged in (cookies must be set).
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body is needed.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Logged out successfully; cookies are cleared. |
  | 401  | Unauthorized | Invalid or missing authentication. |

## Error Handling

Common errors when using the Security endpoints include authentication failures, permission issues, and invalid requests. Here are some explanations and troubleshooting steps:

- **401 Unauthorized**: Occurs when authentication credentials or tokens are invalid, missing, or expired. Troubleshooting: Ensure the user is logged in, check for token expiration, and use the refresh token endpoint if available.
- **403 Forbidden**: Indicates that the user lacks permission for the action, such as accessing a household or member they are not part of. Troubleshooting: Verify the user's membership and ensure the correct IDs are used.
- **404 Not Found**: Happens when a specified resource, like a household or member, does not exist. Troubleshooting: Confirm the ID is correct and exists in the system.
- **400 Bad Request**: Results from missing or invalid input, such as a required PIN not provided. Troubleshooting: Review the request body or parameters and ensure all required fields are included and correctly formatted.

## Tips and Tricks

- Handle cookies automatically in your client application, as tokens are managed via HTTP-only cookies and sent with requests.
- Use the refresh token endpoint proactively when nearing token expiration to avoid interruptions in sessions.
- After selecting a household or member, subsequent requests will use the updated context; ensure your application accounts for cookie updates.
- Test authentication flows in a development environment to understand how cookies are set and cleared.
- For security, avoid storing tokens in local storage; rely on cookie-based management for better protection against common web vulnerabilities.