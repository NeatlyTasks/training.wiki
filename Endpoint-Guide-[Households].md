## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Get Active Household](#2-get-active-household)
  - [3. Update Household](#3-update-household)
  - [4. Delete Household](#4-delete-household)
  - [5. Upload Household Image](#5-upload-household-image)
  - [6. Delete Household Image](#6-delete-household-image)
  - [7. Search Households](#7-search-households)
  - [8. Leave Household](#8-leave-household)
  - [9. Remove Member from Household](#9-remove-member-from-household)
  - [10. Add Managed Member to Household](#10-add-managed-member-to-household)
  - [11. Generate Invite Code](#11-generate-invite-code)
  - [12. List Invite Codes](#12-list-invite-codes)
  - [13. Redeem Association Invite Code](#13-redeem-association-invite-code)
  - [14. Redeem Member Invite Code](#14-redeem-member-invite-code)
  - [15. Edit Invite Code](#15-edit-invite-code)
  - [16. Delete Invite Code](#16-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Households API based on the last three commits that affected relevant files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **July 28, 2025**:
  - Corrected image path handling in the get active household endpoint to ensure proper URL construction.
  - **Breaking Change:** Updated update and delete household endpoints to operate on the active household context, changing endpoint paths and requiring updates to requests that previously specified a household ID.
  - Added an author field to household creation and updates, which may affect how household ownership is handled in responses.

- **July 28, 2025** (earlier commit):
  - Added support for household deletion through a new endpoint targeting the active household.

- **July 22, 2025**:
  - Minor correction in the household creation schema documentation; no changes to functionality or usage.

## Overview
The Households endpoint allows users to manage shared groups for organizing tasks, events, and other data within the Neatly backend API. This feature enables collaboration by creating households, adding members, and handling associated data, improving organization and accessibility for group-based activities.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name and automatically adds the authenticated user as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "Family Home"  // Required string, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully. |
  | 400  | Bad Request   | Invalid input, such as a duplicate household name. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to perform the action. |

### 2. Get Active Household
- **Description**: Retrieves details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses the active household from the authentication context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household details returned successfully, or null if no household is active. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to access the household. |
  | 404  | Not Found     | Active household does not exist. |

### 3. Update Household
- **Description**: Updates the name or active status of the currently active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name":   "Updated Home Name",  // Optional string, must be unique if provided
    "active": true                  // Optional boolean, indicates household activity status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully. |
  | 400  | Bad Request   | Invalid input, such as a duplicate name. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to update the household. |
  | 404  | Not Found     | Household does not exist. |

### 4. Delete Household
- **Description**: Deletes the currently active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to delete the household. |
  | 404  | Not Found     | Household does not exist. |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): Use a file upload mechanism; the body contains a file field named "file".
  ```jsonc
  // Request body is multipart/form-data, not JSON. Include a file part with the key "file".
  // Example in form data:
  // - file: (binary file, e.g., image/jpeg)
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully. |
  | 400  | Bad Request   | Invalid file or input. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to update the household image. |
  | 404  | Not Found     | Household does not exist. |

### 6. Delete Household Image
- **Description**: Removes the image associated with the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully. |
  | 400  | Bad Request   | No image exists to delete. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to delete the household image. |
  | 404  | Not Found     | Household does not exist. |

### 7. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id":     123,                  // Optional integer, filters by specific household ID
    "name":   "Home Search",        // Optional string, filters by household name
    "active": true                  // Optional boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned. |
  | 400  | Bad Request   | Invalid search parameters. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 404  | Not Found     | No households found matching the criteria. |

### 8. Leave Household
- **Description**: Allows the authenticated user to remove themselves from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully. |
  | 400  | Bad Request   | User is not a member of the household. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to leave. |
  | 404  | Not Found     | Household or user not found. |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed; the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully. |
  | 400  | Bad Request   | Member is not part of the household. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to remove members. |
  | 404  | Not Found     | Household or member not found. |

### 10. Add Managed Member to Household
- **Description**: Adds a member managed by the authenticated user to the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed; the managed member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member added successfully. |
  | 400  | Bad Request   | Member is already in the household. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to add the member. |
  | 404  | Not Found     | Household or managed member not found. |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, based on the specified invite type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed; the invite type is in the path (e.g., "association" or "member").
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully. |
  | 400  | Bad Request   | Invalid invite type. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to generate codes. |

### 12. List Invite Codes
- **Description**: Retrieves a list of invite codes for the active household, filtered by invite type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed; the invite type is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned. |
  | 400  | Bad Request   | Invalid invite type. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized to view codes. |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed; the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully. |
  | 400  | Bad Request   | Invalid or expired code, or self-association attempt. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed; the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully. |
  | 400  | Bad Request   | Invalid or expired code, or user already in household. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 404  | Not Found     | Household not found. |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "expires_at": "2025-08-28T00:00:00Z",  // Optional datetime string for new expiration time
    "used":       false                    // Optional boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully. |
  | 400  | Bad Request   | Invalid update data. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Invite code not found. |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed; the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully. |
  | 401  | Unauthorized  | Authentication failed or not provided. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Invite code not found. |

## Error Handling
When using the Households endpoints, common errors may occur due to authentication issues, invalid input, or authorization problems. Here are some typical scenarios and troubleshooting steps:

- **401 Unauthorized**: This indicates an authentication failure. Ensure the user is logged in and the access token is valid. Check for token expiration and refresh it if necessary.
- **403 Forbidden**: This means the user lacks permission. Verify that the user is a member of the household or has the required role (e.g., author or manager). Review household membership and active selection.
- **400 Bad Request**: Often caused by invalid data, such as duplicate names or missing required fields. Validate input against the schema and ensure all constraints are met, like unique household names.
- **404 Not Found**: This occurs when the household, member, or invite code does not exist. Confirm that the IDs or codes are correct and that the resource has not been deleted.
- **General Troubleshooting**: Always check the response body for detailed error messages. If errors persist, ensure the active household is properly set in the user's session and review API logs for additional context.

## Tips and Tricks
To make the most of the Households endpoints, consider the following best practices:

- Always ensure a household is selected before performing actions that require it, to avoid 403 errors.
- Use the search endpoint to efficiently filter households based on common criteria, reducing the need for multiple requests.
- When generating invite codes, note the expiration time and inform users to redeem them promptly.
- Handle image uploads and deletions carefully, as they can affect household representation; test with small files first.
- For member management, leverage the add and remove endpoints to maintain accurate group compositions, and use managed member features for hierarchical access control.
- Monitor response codes to handle errors gracefully in your application, providing user-friendly messages for issues like invalid input or authentication failures.