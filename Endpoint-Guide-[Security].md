## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Login](#1-login)
  - [2. Select Household](#2-select-household)
  - [3. Select Member](#3-select-member)
  - [4. Refresh Token](#4-refresh-token)
  - [5. Logout](#5-logout)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Security API based on the last three commits that modified the API or schema files. Changes are presented in reverse chronological order, focusing on impacts to endpoint usage.

- **July 11, 2025**:
  - Minor documentation updates to the login endpoint; no functional changes or user impact.

## Overview
The Security API handles authentication and session management for the Neatly backend, ensuring secure access to user accounts and household data. It provides endpoints for logging in, selecting households or members, refreshing tokens, and logging out, which help maintain secure, cookie-based sessions. This approach enhances user privacy and simplifies authentication workflows.

## Endpoints
This section details the available endpoints for the Security API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login
- **Description**: Authenticates a user with username and password credentials, issuing access and refresh tokens stored as HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /security/token
  ```
- **Request Body**: The request is sent as form data, not JSON. It requires the following fields:
  - username: The user's username (required).
  - password: The user's password (required).
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK        | Successful login with tokens set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Select Household
- **Description**: Allows an authenticated user to select a specific household, updating the access token to include the household ID for subsequent requests.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/select-household/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK        | Household successfully selected with updated token in cookies. |
  | 403  | Forbidden  | User is not a member of the specified household. |
  | 404  | Not Found  | The specified household does not exist. |

### 3. Select Member
- **Description**: Enables an authenticated user to select an acting member (e.g., for delegation), verifying authorization and optionally a PIN before issuing a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /security/select-member/{member_id}
  ```
- **Request Body**: A JSON object is required if a PIN is needed. Example:
  ```jsonc
  {
    "pin": "123456"  // Optional; string, required if the target member has a PIN set; must match the member's PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK        | Acting member successfully selected with updated token in cookies. |
  | 400  | Bad Request | PIN is required but not provided. |
  | 401  | Unauthorized | Invalid token or PIN provided. |
  | 403  | Forbidden  | User is not authorized to select this member. |
  | 404  | Not Found  | The specified member does not exist. |

  **Flowchart for Member Selection Process**  
  This diagram illustrates the key steps involved in selecting a member, highlighting the authorization and verification workflow.  
  ```mermaid
  graph LR
      A(Start) --> B{Token Valid?}
      B -- Yes --> C{User Authorized?}
      C -- Yes --> D{PIN Required?}
      D -- Yes --> E{PIN Valid?}
      D -- No --> G(Issue New Token)
      E -- Yes --> G
      E -- No --> H[401 Unauthorized]
      C -- No --> F[403 Forbidden]
      B -- No --> H
      G --> I(End)
  ```

### 4. Refresh Token
- **Description**: Refreshes an expired access token using a valid refresh token, issuing a new access token stored in an HTTP-only cookie.
- **Authentication**: No authentication required, but a valid refresh token cookie must be present.
- **HTTP Method and Path**:
  ```http
  POST /security/refresh
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK        | Token successfully refreshed with new access token in cookies. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or user not found. |

### 5. Logout
- **Description**: Ends the user session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required, but typically called after login.
- **HTTP Method and Path**:
  ```http
  POST /security/logout
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK        | User successfully logged out with tokens cleared. |

## Error Handling
Common errors when using the Security API include authentication failures and resource not found issues. Here are troubleshooting steps:
- **401 Unauthorized**: This often occurs due to invalid credentials, expired tokens, or missing authentication. Ensure credentials are correct for login, and use the refresh endpoint if tokens are expired. Check for cookie issues, such as browser settings blocking cookies.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to access a household or member without proper membership. Verify user roles and relationships before making requests.
- **404 Not Found**: Happens when a specified resource (e.g., household or member) does not exist. Confirm IDs are accurate and resources are created in the system.
- **400 Bad Request**: Typically due to missing required fields, like a PIN when needed. Review request bodies and ensure all constraints are met.
- For persistent issues, inspect network responses for detailed error messages and ensure the client handles cookie-based authentication correctly.

## Tips and Tricks
- Always handle cookies securely, as tokens are stored in HTTP-only cookies to prevent JavaScript access and reduce XSS risks.
- Use the refresh endpoint proactively to maintain session validity without interrupting user experience.
- For endpoints requiring login, ensure the access token is up-to-date by calling select household or member endpoints when context changes.
- Test authentication flows in a development environment to understand how cookie settings (e.g., secure flag) affect behavior across different domains or protocols.
- When debugging, log HTTP responses and cookies to identify issues with token expiration or invalid requests.