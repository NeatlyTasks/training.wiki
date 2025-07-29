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
  - [10. Add Managed Member](#10-add-managed-member)
  - [11. Generate Invite Code](#11-generate-invite-code)
  - [12. List Invite Codes](#12-list-invite-codes)
  - [13. Redeem Association Invite Code](#13-redeem-association-invite-code)
  - [14. Redeem Member Invite Code](#14-redeem-member-invite-code)
  - [15. Edit Invite Code](#15-edit-invite-code)
  - [16. Delete Invite Code](#16-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Households API and schema based on the last three commits that modified relevant files. Changes are presented in reverse chronological order, focusing on user-facing impacts such as new endpoints, schema updates, or behavioral changes. Breaking changes that may require frontend updates are marked explicitly.

- **July 28, 2025**:
  - Added a new endpoint to retrieve the active household.
  - Modified the update and delete household endpoints to use a new path based on the active household selection, requiring users to have a household selected in their session.
  - **Breaking Change:** Updated permission checks to restrict updates and deletions to the household author only, which may affect applications relying on broader access.
  - Added an author field to the household model for tracking creators.

- **July 22, 2025**:
  - Minor update to the response schema configuration, with no direct impact on API usage or behavior.

- **July 11, 2025**:
  - Updated the documentation for the household creation endpoint, improving clarity without changing functionality.

## Overview
The Households endpoint enables users to manage household groups within the Neatly backend API. This feature supports creating, updating, and deleting households, as well as handling members and invite codes, facilitating shared organization for groups like families or teams. Benefits include streamlined collaboration on tasks, lists, and events, with controlled access through membership and invitation systems.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available for the Households feature. Endpoints are listed in a logical order, with descriptions, authentication requirements, HTTP method and path, request body examples (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "Family Home"  // Required: The name of the household, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully |
  | 400  | Bad Request   | Household name already exists or invalid input |

### 2. Get Active Household
- **Description**: Retrieves details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses session data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household details returned, or null if no household is active |
  | 403  | Forbidden     | User is not authorized to access the household |
  | 404  | Not Found     | Active household does not exist |

### 3. Update Household
- **Description**: Updates the name or active status of the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name":   "Updated Home Name",  // Optional: New name for the household, must be unique if provided
    "active": true                  // Optional: Set the active status of the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully |
  | 400  | Bad Request   | New name is already taken or invalid input |
  | 403  | Forbidden     | User is not authorized to update the household |
  | 404  | Not Found     | Household does not exist |

### 4. Delete Household
- **Description**: Deletes the active household entirely.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete the household |
  | 404  | Not Found     | Household does not exist |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): Use a file upload with the key "file". No JSON body is used; instead, send a file in multipart/form-data format.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded and household updated |
  | 400  | Bad Request   | Invalid file or upload error |
  | 403  | Forbidden     | User is not authorized to update the household |
  | 404  | Not Found     | Household does not exist |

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
  | 200  | OK            | Image deleted and household updated |
  | 400  | Bad Request   | No image exists to delete |
  | 403  | Forbidden     | User is not authorized to delete the image |
  | 404  | Not Found     | Household does not exist |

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
    "id":     123,                  // Optional: Household ID to search for a specific household
    "name":   "Home Search",        // Optional: Household name to filter results
    "active": true                  // Optional: Filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned |
  | 400  | Bad Request   | Invalid search parameters |
  | 404  | Not Found     | No households match the search, especially if searching by ID |

### 8. Leave Household
- **Description**: Allows the current user to remove themselves from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully |
  | 400  | Bad Request   | User is not a member of the household |
  | 403  | Forbidden     | User is not authorized to leave |
  | 404  | Not Found     | Household or user not found |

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
  | 204  | No Content    | Member removed successfully |
  | 400  | Bad Request   | Member is not in the household |
  | 403  | Forbidden     | User is not authorized to remove members |
  | 404  | Not Found     | Household or member not found |

### 10. Add Managed Member
- **Description**: Adds a managed member to the active household, requiring the user to be a manager of the member.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member added successfully |
  | 400  | Bad Request   | Managed member is already in the household |
  | 403  | Forbidden     | User is not authorized to add the member |
  | 404  | Not Found     | Household or managed member not found |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a specified type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully |
  | 400  | Bad Request   | Invalid invite type |

### 12. List Invite Codes
- **Description**: Lists all invite codes of a specified type for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned |
  | 400  | Bad Request   | Invalid invite type |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully |
  | 400  | Bad Request   | Invalid or expired code, or self-association attempt |
  | 404  | Not Found     | Inviting household not found |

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
  | 200  | OK            | Joined household successfully |
  | 400  | Bad Request   | Invalid or expired code, or user already in household |
  | 404  | Not Found     | Household not found |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "expires_at": "2025-08-01T00:00:00Z",  // Optional: New expiration date and time
    "used":       false                    // Optional: Set the used status of the code
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully |
  | 404  | Not Found     | Invite code not found |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully |
  | 404  | Not Found     | Invite code not found |

## Error Handling
Common errors when using the Households endpoints include authentication issues, invalid inputs, and resource not found scenarios. Here are troubleshooting steps tailored to this feature:

- **400 Bad Request**: Check for invalid data in the request body, such as duplicate household names or missing required fields. Ensure all parameters meet the specified constraints (e.g., string length).
- **403 Forbidden**: Verify that the user is logged in and has the necessary permissions, such as being a member or author of the household. For actions like updating or deleting, confirm the user's role.
- **404 Not Found**: Ensure the household or member ID exists and is correctly referenced. If searching or redeeming codes, validate the input values.
- **General Tips**: Always handle authentication errors by redirecting to login. For multi-step processes like redeeming invite codes, validate each step sequentially to avoid cascading errors.

## Tips and Tricks
- Ensure a household is selected in the user's session before performing actions on the active household to avoid 403 errors.
- Use the search endpoint to efficiently filter households by name or status when managing multiple groups.
- When generating invite codes, note the expiration date to inform users and avoid invalid code errors.
- For image uploads, use appropriate file formats (e.g., JPEG, PNG) to prevent bad request errors.
- Test endpoints with optional parameters to understand default behaviors, such as searching without filters to retrieve all user households.