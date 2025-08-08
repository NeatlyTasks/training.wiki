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
This section summarizes the key changes to the Households API based on the last three commits that affected the API endpoints or schemas. Changes are listed in reverse chronological order, focusing on aspects that impact API usage.

- **August 08, 2025**:
  - Updated the construction of image URLs in responses for better consistency.
  - **Breaking Change:** Modified the response schema for image URLs, changing the data type, which may require updates to how the frontend processes these fields.
- **August 03, 2025**:
  - **Breaking Change:** Updated multiple endpoint paths to include trailing slashes (e.g., changed from `/members/me` to `/members/me/`), necessitating adjustments in API calls to avoid errors.
- **July 28, 2025**:
  - Made a minor adjustment to how image paths are referenced in responses; this should not significantly affect most use cases but ensures correct URL handling.

## Overview
The Households endpoint enables users to manage household groups, facilitating collaboration by organizing members, resources, and activities. This feature supports creating, updating, and deleting households, as well as handling member management and invitations, making it easier to share tasks and events. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Households API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a specified name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "Example Household"  // Required; string with minimum length of 1, must be unique
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully. |
  | 400  | Bad Request   | Invalid input, such as a duplicate household name. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |

### 2. Get Active Household
- **Description**: Retrieves the details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses query parameters or session data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household details returned. |
  | 404  | Not Found     | Active household not found. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |

### 3. Update Household
- **Description**: Updates the details of the active household, such as its name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name":   "Updated Household Name",  // Optional; string with minimum length of 1, must be unique if provided
    "active": true                       // Optional; boolean indicating household status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully. |
  | 400  | Bad Request   | Invalid input, such as a duplicate name. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

### 4. Delete Household
- **Description**: Deletes the active household. This action is permanent and removes all associated data.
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
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): Use a form upload with a file field named "file".
  - Example: Send a multipart/form-data request with a file attached.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully. |
  | 400  | Bad Request   | Invalid file or input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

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
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

### 7. Search Households
- **Description**: Searches for households that the user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id":     123,                       // Optional; positive integer for specific household ID
    "name":   "Search Term",             // Optional; string with minimum length of 1 for name search
    "active": true                       // Optional; boolean for active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned. |
  | 400  | Bad Request   | Invalid search parameters. |
  | 401  | Unauthorized  | Authentication failed. |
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
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household or member not found. |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully. |
  | 400  | Bad Request   | Member is not in the household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household or member not found. |

### 10. Add Managed Member to Household
- **Description**: Adds a member managed by the authenticated user to the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member added successfully. |
  | 400  | Bad Request   | Member is already in the household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household or member not found. |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, based on the specified type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |

### 12. List Invite Codes
- **Description**: Retrieves a list of invite codes for the active household, filtered by type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | No invite codes found. |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate the active household with another household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Association successful. |
  | 400  | Bad Request   | Invalid or expired code. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Household not found. |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully. |
  | 400  | Bad Request   | Invalid, expired, or already used code. |
  | 401  | Unauthorized  | Authentication failed. |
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
    "expires_at": "2025-09-01T00:00:00Z",  // Optional; datetime for new expiration time
    "used":       false                    // Optional; boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully. |
  | 400  | Bad Request   | Invalid input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Invite code not found. |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized. |
  | 404  | Not Found     | Invite code not found. |

## Error Handling
When using the Households API, common errors may occur due to authentication issues, invalid inputs, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **401 Unauthorized**: This indicates an authentication failure. Ensure the user is logged in and the access token is valid. Check for expired tokens and refresh if necessary.
- **403 Forbidden**: The user lacks permission. Verify that the user is a member of the household or has the required role (e.g., manager for adding members). Review household membership status.
- **404 Not Found**: The requested resource (e.g., household or member) does not exist. Confirm the IDs or names used in the request and ensure they are correct.
- **400 Bad Request**: Invalid input was provided. Double-check request bodies for required fields, data types, and constraints (e.g., unique names). For search endpoints, ensure filters are properly formatted.
- If errors persist, inspect response details for specific messages and refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.

## Tips and Tricks
- Always include authentication headers or cookies as required to avoid unnecessary 401 errors.
- Use the search endpoint with optional filters to efficiently query households without fetching all data.
- When updating resources, only send the fields that need to change to minimize data transfer and reduce error risks.
- For invite code workflows, generate codes with appropriate expiration times and monitor their usage to maintain security.
- Handle household selection carefully, as some endpoints require an active household; ensure users have selected one before proceeding.