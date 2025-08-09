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
This section summarizes the key changes to the Security API based on the last three commits that modified the relevant API and schema files. Changes are presented in reverse chronological order, focusing on how they impact API usage.

- **August 8, 2025**
  - Updated cookie security settings to dynamically adjust based on the environment, ensuring better handling of secure cookies in production without affecting core functionality.
  - **Breaking Change:** Modified response schemas for the check login and check login and household endpoints to return JSON data instead of a no-content status, requiring updates to clients expecting the previous response format.
- **August 3, 2025**
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., /login/ instead of /login), which may require adjustments to API calls in applications using the old path formats.
- **July 22, 2025**
  - **Breaking Change:** Added new response models for the check login and check login and household endpoints, changing them from returning no content to providing specific data in the response, which affects how clients parse responses.

## Overview
The Security endpoints handle user authentication, token management, and household selection for the Neatly backend API. This feature ensures secure access to user-specific data, supports session maintenance through tokens, and allows users to manage their household contexts. By using these endpoints, users can authenticate, verify their session status, and switch between households or acting members, enhancing the overall security and usability of the API.

## Endpoints
This section details the available endpoints for the Security feature. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Login
- **Description**: Authenticates a user with their credentials and issues access and refresh tokens stored in HTTP-only cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /login/
  ```
- **Request Body**: The request should be sent with form data containing 'username' and 'password' fields. No JSON body is used.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Successful login with tokens set in cookies. |
  | 401  | Unauthorized | Invalid credentials provided. |

### 2. Check Login
- **Description**: Verifies if the user is logged in by checking the validity of the access token and returns the member's ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /login/check/
  ```
- **Request Body**: No request body is needed, as this is a GET request that relies on the access token in cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User is logged in; returns member ID. |
  | 401  | Unauthorized | Access token is missing or invalid. |

### 3. Check Login and Household
- **Description**: Verifies if the user is logged in and has a household selected, returning the household ID if both conditions are met.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /login/check-household/
  ```
- **Request Body**: No request body is needed, as this is a GET request that relies on the access token in cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | User is logged in and household is selected; returns household ID. |
  | 401  | Unauthorized | Access token is missing or invalid. |
  | 403  | Forbidden    | User is logged in but no household is selected or invalid household. |

### 4. Select Household
- **Description**: Allows a logged-in user to select a specific household, updating the access token to include the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-household/{household_id}/
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Household selected successfully; new token set in cookies. |
  | 401  | Unauthorized | Access token is missing or invalid. |
  | 403  | Forbidden    | User is not a member of the specified household. |
  | 404  | Not Found    | Household with the given ID does not exist. |

### 5. Select Member
- **Description**: Enables a logged-in user to select an acting member (e.g., for delegation), potentially requiring a PIN for verification, and issues a new access token.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /select-member/{member_id}/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "pin": "example_pin"  // Optional; string, required if the target member has a PIN set, must match the member's PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Member selected successfully; new token set in cookies. |
  | 400  | Bad Request  | PIN is required but not provided. |
  | 401  | Unauthorized | Access token is missing, invalid, or PIN is incorrect. |
  | 403  | Forbidden    | User is not authorized to select this member (e.g., not in the same household). |
  | 404  | Not Found    | Member with the given ID does not exist. |

  **Workflow Visualization**:  
  This endpoint involves a multi-step process to ensure secure member selection. The following flowchart outlines the key steps:  
  ```mermaid
  graph LR
  A[Start: Receive Request] --> B{Token Valid?}
  B -- Yes --> C{User Authorized?}
  C -- Yes --> D{PIN Required?}
  D -- Yes --> E{PIN Correct?}
  D -- No --> F[Issue New Token]
  E -- Yes --> F
  E -- No --> G[Return 401 Error]
  C -- No --> H[Return 403 Error]
  B -- No --> I[Return 401 Error]
  F --> J[End: Success]
  G --> J
  H --> J
  I --> J
  ```

### 6. Refresh Token
- **Description**: Refreshes the access token using the refresh token, extending the session without requiring re-authentication.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /refresh/
  ```
- **Request Body**: No request body is needed, as the refresh token is retrieved from cookies.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Token refreshed successfully; new access token set in cookies. |
  | 401  | Unauthorized | Refresh token is missing, invalid, or user not found. |

### 7. Logout
- **Description**: Logs out the user by clearing the access and refresh tokens from cookies.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /logout/
  ```
- **Request Body**: No request body is needed, as the endpoint operates on cookie data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK           | Logout successful; tokens cleared. |
  | 401  | Unauthorized | If tokens are invalid or missing (though not strictly required). |

## Error Handling
When using the Security endpoints, common errors may occur due to authentication issues or invalid inputs. Here are some typical scenarios and troubleshooting steps:
- **401 Unauthorized**: This often indicates missing or invalid tokens. Ensure the user is logged in and the access token is current. Check for token expiration and use the refresh endpoint if needed.
- **403 Forbidden**: Typically occurs when the user lacks permission, such as not being part of a household or attempting to select an unauthorized member. Verify user membership and household selection before retrying.
- **404 Not Found**: This error means the specified resource (e.g., household or member ID) does not exist. Confirm the ID is correct and exists in the system.
- **400 Bad Request**: May happen if required data is missing, like a PIN for member selection. Review the request body or parameters and ensure all necessary fields are provided.
- Always handle token-related errors by implementing retry logic with token refresh to maintain session continuity.

## Tips and Tricks
- **Token Management**: Regularly refresh tokens to avoid expiration issues, especially in long-running sessions. Monitor response cookies for updated tokens after successful requests.
- **Household Selection**: After logging in, always select a household before accessing household-specific endpoints to prevent 403 errors.
- **Error Resilience**: Implement client-side caching of user state (e.g., member ID or household ID) to reduce unnecessary calls to check endpoints, but validate it periodically.
- **Security Best Practices**: Treat tokens as sensitive; avoid logging or exposing them. Use secure connections (HTTPS) to protect cookie data during transmission.
- **Testing**: When developing against this API, test authentication flows in both development and production environments to account for cookie security settings.