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
This section summarizes key changes to the Security API based on the last three commits. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **July 22, 2025**:
  - **Breaking Change:** Changed the response format for the `/login/check` and `/login/check-household` endpoints from a 204 No Content status to JSON responses containing member ID and household ID, respectively. Clients must update to handle the new response structure.
  - Added response models to provide structured data in the responses for better usability.
- **July 13, 2025**:
  - Added new endpoints `/login/check` and `/login/check-household` to verify user login status and household selection. These endpoints return a 204 No Content status if conditions are met.
- **July 11, 2025**:
  - Updated the documentation for the `/login` endpoint; no changes to functionality or schema.

## Overview
The Security endpoints manage user authentication, session handling, and household selection for the Neatly backend API. This feature ensures secure access to personalized data, supports token-based authentication for maintaining user sessions, and allows users to switch contexts like households or acting members. By handling these aspects, it provides a robust foundation for building secure applications that protect user privacy and data integrity.

## Endpoints
This section details the available endpoints for the Security feature. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Login
- **Description**: Authenticates a user with username and password, issuing access and refresh tokens stored in HTTP-only cookies for secure session management.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login
  ```
- **Request Body**: Sent as form data (not JSON) with the following fields:
  - `username`: The user's username (required).
  - `password`: The user's password (required).
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Login successful; tokens are set in cookies. |
  | 401  | Unauthorized  | Invalid credentials provided. |

### 2. Check Login
- **Description**: Verifies if the user is logged in by checking the validity of the access token, returning the member ID if authenticated.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check
  ```
- **Request Body**: No request body is needed, as this is a GET request that relies on the access token in cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | User is logged in; returns member ID. |
  | 401  | Unauthorized  | Access token is missing or invalid. |

### 3. Check Login and Household
- **Description**: Confirms that the user is logged in and has a household selected, returning the household ID if both conditions are met.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household
  ```
- **Request Body**: No request body is needed, as this is a GET request that relies on the access token in cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | User is logged in and household is selected; returns household ID. |
  | 401  | Unauthorized  | Access token is missing or invalid. |
  | 403  | Forbidden     | User is logged in but no household is selected or invalid. |

### 4. Select Household
- **Description**: Allows a logged-in user to select a specific household, updating the access token to include the household ID for context-specific operations.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household selected successfully; new access token is set in cookies. |
  | 401  | Unauthorized  | Access token is missing or invalid. |
  | 403  | Forbidden     | User is not a member of the specified household. |
  | 404  | Not Found     | Specified household does not exist. |

### 5. Select Member
- **Description**: Enables a user to select an acting member (e.g., for delegation), requiring verification of authorization and optionally a PIN, then issues a new access token.
- **Authentication**: No authentication required (handled via token in cookies).
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}
  ```
- **Request Body Example** (JSON format):
  ```jsonc
  {
    "pin": "123456"  // Optional; string value required if the target member has a PIN set; max length 6 characters
  }
  ```
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Acting member selected successfully; new access token is set in cookies. |
  | 400  | Bad Request   | PIN is required but not provided or invalid. |
  | 401  | Unauthorized  | Token is invalid or missing. |
  | 403  | Forbidden     | Not authorized to select this member (e.g., not in the same household). |
  | 404  | Not Found     | Specified member does not exist. |

  **Workflow Visualization**:  
  This endpoint involves a multi-step process to ensure secure member selection. The following flowchart outlines the key steps:  
  ```mermaid
  graph LR
  subgraph Start
      A((Start)) -- Decode token --> B{Token valid?}
  end
  B -- Yes --> C{User exists?}
  B -- No --> E[401 Unauthorized]
  C -- Yes --> D{Target member exists?}
  C -- No --> F[401 Unauthorized]
  D -- Yes --> G{Authorized to select?}
  D -- No --> H[404 Not Found]
  G -- Yes --> I{PIN required?}
  G -- No --> J[403 Forbidden]
  I -- Yes --> K{PIN valid?}
  I -- No --> L[400 Bad Request: PIN required]
  K -- Yes --> M[Issue new token]
  K -- No --> N[401 Invalid PIN]
  M -- Success --> O((End))
  ```

### 6. Refresh Token
- **Description**: Refreshes the access token using the refresh token, extending the user's session without requiring re-authentication.
- **Authentication**: No authentication required (handled via refresh token in cookies).
- **HTTP Method and Path**:
  ```http
  POST /refresh
  ```
- **Request Body**: No request body is needed, as it relies on the refresh token in cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Token refreshed successfully; new access token is set in cookies. |
  | 401  | Unauthorized  | Refresh token is missing, invalid, or user not found. |

### 7. Logout
- **Description**: Ends the user's session by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required (handled via cookies).
- **HTTP Method and Path**:
  ```http
  POST /logout
  ```
- **Request Body**: No request body is needed, as it operates on the existing cookies.
- **HTTP Responses**:
  | Code | Name           | Description |
  |------|---------------|-------------|
  | 200  | OK            | Logout successful; tokens are cleared. |
  | 401  | Unauthorized  | If tokens are invalid or missing (though not strictly required). |

## Error Handling
Common errors when using the Security endpoints include authentication failures, invalid inputs, and authorization issues. Here are some troubleshooting steps:
- **401 Unauthorized**: This often occurs due to invalid or expired tokens. Ensure the user is logged in and tokens are current; consider calling the refresh endpoint or logging in again.
- **403 Forbidden**: Indicates a lack of permissions, such as attempting to access a household or member without proper membership. Verify the user's context and ensure they are part of the required group.
- **404 Not Found**: Happens when a specified resource (e.g., household or member) does not exist. Double-check the IDs being used and confirm they are correct.
- **400 Bad Request**: Typically results from missing or malformed input, like a required PIN not provided. Review the request body for completeness and adherence to schema constraints.
- For token-related issues, always check cookie settings in the client application, as tokens are stored in HTTP-only cookies and may not be directly accessible.

## Tips and Tricks
- Always handle token refreshes proactively to maintain session continuity, especially in long-running applications.
- Use the check endpoints (`/login/check` and `/login/check-household`) before performing actions that require authentication to avoid unnecessary errors.
- When switching households or members, ensure the client updates its state to reflect the new context, as this may affect data visibility in other API calls.
- Test endpoints in a development environment first to understand cookie handling, as tokens are managed via cookies rather than response bodies.
- For security, avoid logging sensitive information like tokens or passwords; focus on error details provided in responses for debugging.