## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login](#1-login)
  - [2. Login Check](#2-login-check)
  - [3. Login Check with Household](#3-login-check-with-household)
  - [4. Select Household](#4-select-household)
  - [5. Select Member](#5-select-member)
  - [6. Refresh Token](#6-refresh-token)
  - [7. Logout](#7-logout)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes changes to the Security API based on the last 5 commits, focusing on aspects that affect API usage. Changes are listed in reverse chronological order by commit date.

- **July 13, 2025**:
  - **Breaking Change:** Endpoint path changed from `/token` to `/login`, requiring updates to any clients using the old path.
  - Added new endpoint: GET `/login/check` to verify if a user is logged in.
  - Added new endpoint: GET `/login/check-household` to verify if a user is logged in and has a household selected.

- **July 11, 2025** (commit c260b70):
  - No significant changes to API functionality or endpoints.

- **July 11, 2025** (commit d22a100):
  - No significant changes to API functionality or endpoints.

- **July 10, 2025**:
  - Added new endpoint: POST `/select-member/{member_id}` to allow selection of an acting member.

- **July 7, 2025**:
  - No significant changes to API functionality or endpoints.

## Overview
The Security endpoints manage user authentication and session handling for the Neatly backend API. They provide mechanisms for logging in, verifying sessions, selecting households or acting members, refreshing tokens, and logging out. This ensures secure access to user-specific features, protecting sensitive data and maintaining session integrity.

## Endpoints
This section details the available endpoints for the Security API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login
- **Description**: Authenticates a user with credentials and issues access and refresh tokens stored in HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login
  ```
- **Request Body**: The request is sent as form data, not JSON. It requires the following fields:
  - `username`: The user's username (required).
  - `password`: The user's password (required).
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK             | Successful login with a confirmation message. |
  | 401  | Unauthorized   | Invalid credentials provided. |

### 2. Login Check
- **Description**: Verifies if the user is logged in by checking the validity of the access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check
  ```
- **Request Body**: No request body is needed, as this endpoint only checks the existing token in cookies.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content     | User is authenticated successfully. |
  | 401  | Unauthorized   | Token is missing or invalid. |

### 3. Login Check with Household
- **Description**: Verifies if the user is logged in and has a household selected by checking the access token and household details.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household
  ```
- **Request Body**: No request body is needed, as this endpoint relies on the token in cookies for verification.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content     | User is authenticated and has a household selected. |
  | 401  | Unauthorized   | Token is missing or invalid. |
  | 403  | Forbidden      | User is logged in but no household is selected or invalid. |

### 4. Select Household
- **Description**: Allows a logged-in user to select a specific household, updating the access token to include the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK             | Household selected successfully with a confirmation message. |
  | 401  | Unauthorized   | User is not logged in. |
  | 403  | Forbidden      | User is not a member of the specified household. |
  | 404  | Not Found      | Household with the given ID does not exist. |

### 5. Select Member
- **Description**: Allows a logged-in user to select an acting member, potentially requiring a PIN for verification, and issues a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}
  ```
- **Request Body**: A JSON object is required with the following attributes:
  ```jsonc
  {
    "pin": "1234"  // Optional, required if the target member has a PIN set; string, must match the member's PIN if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK             | Member selected successfully with a confirmation message. |
  | 400  | Bad Request    | PIN is required but not provided. |
  | 401  | Unauthorized   | Invalid or missing token, or invalid PIN. |
  | 403  | Forbidden      | User is not authorized to select this member. |
  | 404  | Not Found      | Member with the given ID does not exist. |

  **Workflow Visualization**: The following flowchart illustrates the multi-step process for selecting a member, including authorization and PIN verification.
  ```mermaid
  graph LR
      A(Start) --> B{Decode Token}
      B -->|Valid| C{Find Auth User}
      B -->|Invalid| D[401 Unauthorized]
      C -->|User Found| E{Find Target Member}
      C -->|User Not Found| F[401 Unauthorized]
      E -->|Member Found| G{Verify Authorization}
      E -->|Member Not Found| H[404 Not Found]
      G -->|Authorized| I{Verify PIN if Required}
      G -->|Not Authorized| J[403 Forbidden]
      I -->|PIN Valid or Not Required| K[Issue New Token and Return 200]
      I -->|PIN Required and Invalid| L[401 Unauthorized]
  ```

### 6. Refresh Token
- **Description**: Refreshes the access token using a valid refresh token, issuing a new access token.
- **Authentication**: No authentication required, but a valid refresh token must be present in cookies.
- **HTTP Method and Path**:
  ```http
  POST /refresh
  ```
- **Request Body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK             | Token refreshed successfully with a confirmation message. |
  | 401  | Unauthorized   | Refresh token is missing or invalid. |

### 7. Logout
- **Description**: Logs out the user by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /logout
  ```
- **Request Body**: No request body is needed, as this endpoint only clears cookies.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK             | Logout successful with a confirmation message. |

## Error Handling
Common errors when using the Security endpoints include authentication failures and authorization issues. Here are some examples and troubleshooting steps:
- **401 Unauthorized**: Occurs when credentials, tokens, or PINs are invalid or missing. Troubleshoot by verifying that the correct username, password, or token is provided, and ensure the token has not expired.
- **403 Forbidden**: Happens when a user lacks permission, such as attempting to access or select a household or member they are not part of. Check user membership and ensure the correct household or member ID is used.
- **404 Not Found**: Returned when a specified household or member does not exist. Confirm that the ID is correct and exists in the system.
- **400 Bad Request**: Indicates issues like missing required fields (e.g., PIN when needed). Ensure all necessary data is included in the request.
Always handle errors gracefully in your application by checking response codes and providing user-friendly messages.

## Tips and Tricks
- Use the `/login/check` and `/login/check-household` endpoints before performing actions that require authentication to avoid unnecessary errors.
- Implement automatic token refresh using the `/refresh` endpoint when access tokens expire to maintain seamless user sessions.
- When selecting households or members, handle potential 403 errors by guiding users to verify their account settings or memberships.
- Test endpoints in a development environment with invalid inputs to understand error responses and improve application robustness.
- Store sensitive data like passwords securely and avoid hardcoding them in requests; use secure methods for credential input.