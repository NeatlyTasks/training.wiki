## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login Endpoint](#1-login-endpoint)
  - [2. Select Household Endpoint](#2-select-household-endpoint)
  - [3. Refresh Token Endpoint](#3-refresh-token-endpoint)
  - [4. Logout Endpoint](#4-logout-endpoint)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Security endpoints for the Neatly backend API handle user authentication and session management. This includes logging in, selecting a household, refreshing access tokens, and logging out. These endpoints provide a secure way to manage user sessions using HTTP-only cookies, helping to protect user data and ensure proper access control.

## Endpoints

### 1. Login Endpoint

Description: Authenticate a user with their credentials and receive access and refresh tokens stored in HTTP-only cookies.

Authentication: No authentication required.

HTTP method and path:
```http
POST /security/token
```

Request body: The request should be sent with form data, as this endpoint does not accept JSON. The form data must include the following fields:
- username: The user's username (required).
- password: The user's password (required).

Example form data submission (not JSON):
```
username=myusername&password=mypassword
```

Response table:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Login successful; access and refresh tokens are set in cookies. |
| 401  | Unauthorized  | Invalid credentials provided. |

### 2. Select Household Endpoint

Description: Select a specific household for the authenticated user, which updates the access token to include household context.

Authentication: Requires the user to be logged in.

HTTP method and path:
```http
POST /security/select-household/{household_id}
```

Request body: No request body is needed, as the household ID is provided in the URL path.

Response table:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Household selection successful; a new access token is set in cookies. |
| 401  | Unauthorized  | User is not logged in. |
| 403  | Forbidden     | User is not a member of the specified household. |
| 404  | Not Found     | The specified household does not exist. |

### 3. Refresh Token Endpoint

Description: Refresh the access token using a valid refresh token, ensuring continued access without re-authentication.

Authentication: Requires a valid refresh token to be present in the cookies.

HTTP method and path:
```http
POST /security/refresh
```

Request body: No request body is needed, as the refresh token is retrieved from the cookies.

Response table:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Token refresh successful; a new access token is set in cookies. |
| 401  | Unauthorized  | Refresh token is missing, invalid, or the user does not exist. |

### 4. Logout Endpoint

Description: End the user session by clearing the access and refresh tokens from the cookies.

Authentication: No authentication required.

HTTP method and path:
```http
POST /security/logout
```

Request body: No request body is needed.

Response table:

| Code | Name          | Description |
|------|---------------|-------------|
| 200  | OK            | Logout successful; tokens are cleared from cookies. |

## Error Handling

Common errors when using the Security endpoints include authentication failures, invalid inputs, and resource not found issues. For example:
- **401 Unauthorized**: This often occurs due to incorrect credentials, missing tokens, or an invalid refresh token. To troubleshoot, verify that the username and password are correct for login, or ensure a valid refresh token is present for token refresh operations.
- **403 Forbidden**: This indicates a lack of permission, such as attempting to select a household the user is not part of. Check user membership and ensure the correct household ID is used.
- **404 Not Found**: This happens when a resource, like a household, does not exist. Confirm the ID is valid and exists in the system.
Always review the response details for specific error messages, and handle retries or re-authentication as needed based on the error code.

## Tips and Tricks

- Ensure your client application handles HTTP-only cookies correctly, as tokens are stored and managed through cookies rather than being returned in the response body.
- Use the refresh token endpoint proactively to obtain new access tokens before they expire, avoiding interruptions in sessions.
- After logging in, select a household if your application requires household-specific features, as this may be necessary for accessing other API endpoints.
- Test endpoints in a secure environment and handle errors gracefully to improve user experience, such as prompting for re-login on authentication failures.