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
The Security endpoints manage user authentication and session handling for the Neatly backend API. They provide secure ways to log in, select a household, refresh tokens, and log out, ensuring that access to other API features is protected through token-based authentication stored in HTTP-only cookies.

## Endpoints

### 1. Login
- **Description**: Authenticates a user with their credentials and issues access and refresh tokens, which are set as cookies for subsequent requests.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  POST /security/token
  ```
- **Request body**: The request should be sent as form data (not JSON) with the following fields. Use a form submission or appropriate HTTP client to send this data.
  - username: The user's username (required)
  - password: The user's password (required)
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with tokens set in cookies |
  | 401  | Unauthorized | Invalid credentials provided |

### 2. Select Household
- **Description**: Allows an authenticated user to select a specific household, updating the access token to include the household ID for context-aware operations.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request body**: No request body is needed, as the household ID is provided in the path.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household selected successfully with updated token |
  | 403  | Forbidden     | User is not a member of the specified household |
  | 404  | Not Found     | The specified household does not exist |

### 3. Refresh Token
- **Description**: Refreshes the access token using a valid refresh token, ensuring continued access without requiring re-authentication.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  POST /security/refresh
  ```
- **Request body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token refreshed successfully with new access token |
  | 401  | Unauthorized | Refresh token is missing, invalid, or associated user not found |

### 4. Logout
- **Description**: Ends the user's session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  POST /security/logout
  ```
- **Request body**: No request body is needed.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User logged out successfully with tokens cleared |

## Error Handling
- **401 Unauthorized**: Occurs when credentials or tokens are invalid or missing. Troubleshooting: Verify that the username and password are correct for login, ensure cookies are not blocked or expired, and check for any cookie management issues in the browser or client.
- **403 Forbidden**: Happens when a user attempts an action they are not permitted to perform, such as selecting a household they do not belong to. Troubleshooting: Confirm the user's membership in the household and ensure the correct household ID is used.
- **404 Not Found**: Indicates that a requested resource, like a household, does not exist. Troubleshooting: Double-check the ID provided in the request and ensure it matches an existing resource.
- **General network errors**: If API calls fail due to connectivity issues, ensure the endpoint URL is correct and the server is reachable. Check for any CORS or firewall restrictions.

## Tips and Tricks
- Always refresh the access token before it expires to avoid session interruptions; monitor token validity in your application logic.
- Use the logout endpoint to properly end user sessions and clear sensitive data from cookies.
- For household-based operations, ensure the household is selected after login to access context-specific features.
- Handle form data submissions correctly for the login endpoint, using appropriate HTTP methods and content types.
- Test authentication flows in a development environment to understand how cookies are managed across requests.