## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#create-household)
  - [2. Get Active Household](#get-active-household)
  - [3. Update Household](#update-household)
  - [4. Delete Household](#delete-household)
  - [5. Upload Household Image](#upload-household-image)
  - [6. Delete Household Image](#delete-household-image)
  - [7. Search Households](#search-households)
  - [8. Leave Household](#leave-household)
  - [9. Remove Member from Household](#remove-member-from-household)
  - [10. Add Managed Member to Household](#add-managed-member-to-household)
  - [11. Generate Invite Code](#generate-invite-code)
  - [12. List Invite Codes](#list-invite-codes)
  - [13. Redeem Association Invite Code](#redeem-association-invite-code)
  - [14. Redeem Member Invite Code](#redeem-member-invite-code)
  - [15. Edit Invite Code](#edit-invite-code)
  - [16. Delete Invite Code](#delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Households API based on the last three commits that affected the API and related schemas. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 08, 2025**
  - Updated cookie security settings for access tokens to adapt to different environments.
  - **Breaking Change:** Changed the format of image URLs in household responses, which may require updates to how clients parse and handle these URLs.
  - Updated CORS configuration to better manage allowed origins for cross-origin requests.

- **August 03, 2025**
  - **Breaking Change:** Modified endpoint paths by adding trailing slashes (e.g., changed from `/members/me` to `/members/me/`), requiring updates to API calls in clients.

## Overview
The Households endpoint enables users to manage group-based organizations, facilitating collaboration on shared resources such as tasks, lists, and events. This feature supports creating, updating, and deleting households, as well as handling member management and invitations, which helps streamline group activities and permissions.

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
  {
    "name": "Family Home"  // Required; the name of the household, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully |
  | 400  | Bad Request   | Invalid input or household name already exists |

### 2. Get Active Household
- **Description**: Retrieves the details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household details returned successfully |
  | 403  | Forbidden     | User is not authorized or not a member |
  | 404  | Not Found     | No active household or household does not exist |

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
    "name":   "Updated Home",  // Optional; new household name, must be unique if provided
    "active": true             // Optional; whether the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully |
  | 400  | Bad Request   | Invalid input or name conflict |
  | 403  | Forbidden     | User is not authorized to update |
  | 404  | Not Found     | Household does not exist |

### 4. Delete Household
- **Description**: Deletes the active household entirely.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete |
  | 404  | Not Found     | Household does not exist |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): This endpoint uses multipart/form-data for file uploads. The request should include a file field named "file".
  ```jsonc
  {
    "file": "image.jpg"  // Required; the image file to upload, typically an image format like JPEG or PNG
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded and household updated |
  | 400  | Bad Request   | Invalid file or upload error |
  | 403  | Forbidden     | User is not authorized to update |
  | 404  | Not Found     | Household does not exist |

### 6. Delete Household Image
- **Description**: Removes the image associated with the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted and household updated |
  | 400  | Bad Request   | No image exists to delete |
  | 403  | Forbidden     | User is not authorized to delete |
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
    "id":     123,         // Optional; the household ID to search for
    "name":   "Home",      // Optional; the household name to search for, must be at least 1 character long
    "active": true         // Optional; filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned |
  | 400  | Bad Request   | Invalid search criteria |
  | 404  | Not Found     | No households found matching the criteria |

### 8. Leave Household
- **Description**: Allows the authenticated user to remove themselves from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully |
  | 400  | Bad Request   | User is not a member of the household |
  | 403  | Forbidden     | User is not authorized |
  | 404  | Not Found     | Household or user does not exist |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully |
  | 400  | Bad Request   | Member is not part of the household |
  | 403  | Forbidden     | User is not authorized to remove members |
  | 404  | Not Found     | Household or member does not exist |

### 10. Add Managed Member to Household
- **Description**: Adds a member managed by the authenticated user to the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the managed member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member added successfully |
  | 400  | Bad Request   | Member is already in the household |
  | 403  | Forbidden     | User is not authorized or not a manager |
  | 404  | Not Found     | Household or managed member does not exist |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, based on the specified invite type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully |
  | 400  | Bad Request   | Invalid invite type or other error |

### 12. List Invite Codes
- **Description**: Retrieves a list of invite codes for the active household based on the specified invite type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned |
  | 400  | Bad Request   | Invalid invite type |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate the active household with another household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully |
  | 400  | Bad Request   | Invalid or expired invite code |
  | 403  | Forbidden     | User is not authorized |
  | 404  | Not Found     | Household not found |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully |
  | 400  | Bad Request   | Invalid, expired, or already used invite code |
  | 404  | Not Found     | Household not found |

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
    "expires_at": "2025-09-01T00:00:00",  // Optional; new expiration datetime
    "used":       false                   // Optional; new used status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully |
  | 404  | Not Found     | Invite code not found |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully |
  | 404  | Not Found     | Invite code not found |

## Error Handling
When using the Households API, common errors may occur due to authentication issues, invalid input, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: This often results from invalid data, such as a duplicate household name or missing required fields. Ensure all input data meets the schema constraints and check for uniqueness where applicable.
- **403 Forbidden**: Indicates a lack of permissions, such as attempting to update a household without being a member. Verify that the user is authenticated and has the correct role or membership.
- **404 Not Found**: Occurs when a resource, like a household or member, does not exist. Confirm that the IDs or names provided are correct and that the resource has not been deleted.
- **General Authentication Errors**: If authentication fails, ensure the user is logged in and, for household-specific endpoints, that a household is selected in the session. Refer to the Security Guide for authentication troubleshooting.

## Tips and Tricks
- Always use unique names when creating households to avoid conflicts and ensure smooth API interactions.
- Leverage the search endpoint to efficiently find and list households you are part of, especially when filters are applied.
- When managing invite codes, generate them with appropriate expiration times to maintain security and validity.
- For image uploads, use standard image formats (e.g., JPEG, PNG) to ensure compatibility and successful processing.
- Monitor response codes closely; a 204 No Content often indicates success with no data returned, so handle it accordingly in your application logic.