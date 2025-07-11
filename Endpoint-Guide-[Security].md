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
No recent changes to the `Security` API in the last 3 commits.

## Overview
The Security endpoints manage authentication and session handling for the Neatly backend API. They provide mechanisms for user login, token management, household and member selection, and logout, ensuring secure access to protected resources. This helps maintain user sessions, enforce access controls, and support features like multi-user households.

## Endpoints

### 1. Login
- **Description**: Authenticates a user with username and password, issuing access and refresh tokens stored in HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /token
  ```
- **Request Body**: The request uses form data instead of JSON. It requires the following fields:
  - username: The user's username (required).
  - password: The user's password (required).
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with tokens issued. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Select Household
- **Description**: Allows a logged-in user to select a household by ID, updating the access token to include the household information.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}
  ```
- **Request Body**: No request body needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household selected successfully with updated token. |
  | 403  | Forbidden    | User is not a member of the specified household. |
  | 404  | Not Found    | Household with the given ID does not exist. |

### 3. Select Member
- **Description**: Enables a logged-in user to select an acting member (e.g., for impersonation or switching users within a household), requiring verification steps like PIN if applicable.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "pin": "123456"  // Optional. The PIN for the member, required if the member has a PIN set; string with length constraints based on system policy.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Acting member selected successfully with updated token. |
  | 400  | Bad Request  | PIN is required but not provided. |
  | 401  | Unauthorized | Invalid token or PIN provided. |
  | 403  | Forbidden    | Not authorized to select the specified member. |
  | 404  | Not Found    | Member with the given ID does not exist. |

  **Flowchart for Select Member Process**  
  This diagram illustrates the key steps involved in selecting a member, including authentication and verification.

  ```mermaid
  graph LR
  subgraph Start
  A[Receive Request] --> B[Decode Token]
  end
  B --> C{Token Valid?}
  C -- No --> D[Return 401 Unauthorized]
  C -- Yes --> E[Fetch Auth User]
  E --> F{User Exists?}
  F -- No --> G[Return 401 Unauthorized]
  F -- Yes --> H[Fetch Target Member]
  H --> I{Member Exists?}
  I -- No --> J[Return 404 Not Found]
  I -- Yes --> K{Check Authorization}
  K -- No --> L[Return 403 Forbidden]
  K -- Yes --> M{Check PIN Required}
  M -- Yes --> N{Verify PIN}
  N -- No --> O[Return 401 Unauthorized]
  N -- Yes --> P[Issue New Token]
  P --> Q[Return 200 OK]
  M -- No --> P
  ```

### 4. Refresh Token
- **Description**: Refreshes an expired access token using a valid refresh token, issuing a new access token stored in an HTTP-only cookie.
- **Authentication**: Requires the user to be logged in (via refresh token).
- **HTTP Method and Path**:
  ```http
  POST /refresh
  ```
- **Request Body**: No request body needed, as the refresh token is retrieved from cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token refreshed successfully. |
  | 401  | Unauthorized | Refresh token is missing or invalid. |

### 5. Logout
- **Description**: Ends the user session by clearing authentication cookies, logging the user out.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /logout
  ```
- **Request Body**: No request body needed, as the endpoint operates on cookies.
- **HTTP Responses**:
  | Code | Name    | Description |
  |------|---------|-------------|
  | 200  | OK     | Logout successful with cookies cleared. |

## Error Handling
- **401 Unauthorized**: Occurs when invalid credentials, tokens, or PINs are provided. Troubleshoot by verifying user input and ensuring tokens are not expired or tampered with.
- **403 Forbidden**: Happens when a user lacks permission, such as not being a member of a household. Check user roles and household memberships before making requests.
- **404 Not Found**: Returned if a household or member ID does not exist. Ensure IDs are correct and exist in the system.
- **400 Bad Request**: Indicates issues like missing required fields (e.g., PIN). Validate request data before submission.
- General advice: Always handle errors gracefully in your application, and consider logging error details for debugging without exposing sensitive information.

## Tips and Tricks
- Ensure secure handling of cookies by using HTTPS to prevent token interception.
- Implement automatic token refresh in your client application to maintain seamless sessions.
- When switching households or members, verify the new context immediately to avoid inconsistent behavior.
- Test endpoints with invalid inputs to understand error responses and improve user experience.
- Use the refresh token endpoint proactively before access tokens expire to minimize disruptions.