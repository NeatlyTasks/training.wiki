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
This section summarizes key changes to the Households API based on the last three commits that affected the API and related schemas. Changes are listed in reverse chronological order, focusing on impacts to API usage such as endpoint modifications, schema updates, or behavioral changes. Breaking changes that require updates to client applications are marked explicitly.

- **August 03, 2025**:
  - Added trailing slashes to various endpoint paths (e.g., /members/me/, /invite-code/{invite_type}/). **Breaking Change:** Clients must update requests to include trailing slashes to avoid 404 errors.
  - Updated endpoint paths for member management and invite code operations to ensure consistency.

- **July 28, 2025** (commit dd39057):
  - Corrected a reference in the Get Active Household endpoint to properly handle image paths, improving reliability when retrieving household details.

- **July 28, 2025** (commit e8ef539):
  - Added an author field to household creation and responses, providing additional metadata about the household creator.
  - Changed update and delete endpoints to use a new /active/ path and dependency, simplifying household selection. **Breaking Change:** Existing clients using old paths (e.g., / without /active/) must be updated to use the new paths.
  - Removed an outdated delete endpoint, consolidating deletion logic under the /active/ path. **Breaking Change:** Clients relying on the old endpoint will need to switch to the new one.

## Overview
The Households endpoint enables users to manage household groups, facilitating organization of shared resources, members, and activities. This feature supports creating, updating, and deleting households, as well as handling member additions, removals, and invite codes for collaboration. Benefits include streamlined group management, improved data organization, and enhanced user experiences for multi-user scenarios.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Households API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {                     // Example request body for creating a household
    "name": "Family Home" // Required: The name of the household, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Household created successfully       |
  | 400  | Bad Request   | Household name already exists        |
  | 401  | Unauthorized  | Authentication failed                |
  | 403  | Forbidden     | User not authorized                  |

### 2. Get Active Household
- **Description**: Retrieves details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses query parameters or session data.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household retrieved successfully     |
  | 404  | Not Found     | Active household does not exist      |
  | 403  | Forbidden     | User not a member of the household   |

### 3. Update Household
- **Description**: Updates the name or active status of the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {                     // Example request body for updating a household
    "name": "Updated Home", // Optional: New name for the household, must be unique if provided
    "active": false         // Optional: New active status for the household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household updated successfully       |
  | 400  | Bad Request   | New household name already exists    |
  | 403  | Forbidden     | User not authorized to update        |
  | 404  | Not Found     | Household not found                  |

### 4. Delete Household
- **Description**: Deletes the active household entirely.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Household deleted successfully       |
  | 403  | Forbidden     | User not authorized to delete        |
  | 404  | Not Found     | Household not found                  |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): This endpoint uses multipart/form-data for file uploads. The request should include a file field named "file".
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image uploaded successfully          |
  | 400  | Bad Request   | Invalid file or upload error         |
  | 403  | Forbidden     | User not authorized to update        |
  | 404  | Not Found     | Household not found                  |

### 6. Delete Household Image
- **Description**: Removes the image associated with the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image deleted successfully           |
  | 400  | Bad Request   | No image exists to delete            |
  | 403  | Forbidden     | User not authorized to delete        |
  | 404  | Not Found     | Household not found                  |

### 7. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {                     // Example request body for searching households
    "id": 123,          // Optional: Household ID to search for a specific household
    "name": "Home",     // Optional: Household name to filter results
    "active": true      // Optional: Filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Households found and returned        |
  | 404  | Not Found     | No households match the search       |
  | 401  | Unauthorized  | Authentication failed                |

### 8. Leave Household
- **Description**: Removes the authenticated user from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | User left household successfully     |
  | 400  | Bad Request   | User not in the household            |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Household not found                  |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member removed successfully          |
  | 400  | Bad Request   | Member not in the household          |
  | 403  | Forbidden     | User not authorized to remove        |
  | 404  | Not Found     | Household or member not found        |

### 10. Add Managed Member to Household
- **Description**: Adds a managed member (e.g., a dependent) to the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member added successfully            |
  | 400  | Bad Request   | Member already in household          |
  | 403  | Forbidden     | User not authorized to add           |
  | 404  | Not Found     | Household or member not found        |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a specified type (e.g., association or member).
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Invite code generated successfully   |
  | 400  | Bad Request   | Invalid invite type                  |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Household not found                  |

### 12. List Invite Codes
- **Description**: Lists all invite codes of a specified type for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Invite codes listed successfully     |
  | 400  | Bad Request   | Invalid invite type                  |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Household not found                  |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Households associated successfully   |
  | 400  | Bad Request   | Invalid or expired invite code       |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Household not found                  |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Joined household successfully        |
  | 400  | Bad Request   | Invalid, expired, or already used code |
  | 401  | Unauthorized  | Authentication failed                |
  | 404  | Not Found     | Household not found                  |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {                     // Example request body for editing an invite code
    "expires_at": "2025-09-01T00:00:00Z", // Optional: New expiration datetime in ISO format
    "used": true                           // Optional: New used status (true or false)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Invite code updated successfully     |
  | 400  | Bad Request   | Invalid update data                  |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Invite code not found                |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Invite code deleted successfully     |
  | 403  | Forbidden     | User not authorized                  |
  | 404  | Not Found     | Invite code not found                |

## Error Handling
Common errors when using the Households API include authentication issues, invalid data, and authorization failures. Here are some troubleshooting steps:
- **401 Unauthorized**: Ensure the user is logged in and the access token is valid. Check the [Security Guide](Endpoint-Guide-[Security]) for token refresh or re-authentication.
- **403 Forbidden**: Verify that the user is a member of the household or has the necessary permissions (e.g., only the author can delete a household). Review user roles and household membership.
- **400 Bad Request**: Confirm that request data meets schema requirements, such as unique names or valid formats. Use the provided request body examples to validate inputs.
- **404 Not Found**: Ensure the household or resource (e.g., member ID, invite code) exists. Double-check IDs and paths for typos.
- For network errors, inspect response details for specific messages and retry requests if transient issues are suspected.

## Tips and Tricks
- Always ensure a household is selected before performing actions on /active/ endpoints to avoid 403 errors.
- Use the search endpoint to efficiently query households without iterating through all possibilities.
- When generating invite codes, note the expiration date and inform users to redeem them promptly.
- Handle image uploads with appropriate file types (e.g., JPEG, PNG) to prevent 400 errors.
- For multi-user applications, implement client-side caching of household data to reduce API calls and improve performance.