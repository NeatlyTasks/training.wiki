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
This section summarizes key changes to the Households API based on the last three commits that affected relevant files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 24, 2025**:
  - Updated the create household endpoint to automatically set the household as active for the user and include active members in the response.
  - **Breaking Change:** Modified response schemas for several endpoints (e.g., create, update, get active household) to include active members, requiring updates to handle the new structure.
  - Added functionality to set the active household when adding managed members, ensuring consistency in household management.
  - Enhanced error handling and authorization checks in member management endpoints.

- **August 09, 2025**:
  - Added a relationship for feedbacks in the household model, which may affect how household data is retrieved or associated in related endpoints.
  - No direct changes to Households endpoints, but this could influence data consistency in searches or updates.

- **August 08, 2025**:
  - Updated cookie security settings to use environment-based configuration, improving authentication reliability in different deployment scenarios.
  - Refined URL handling in responses for image uploads, ensuring consistent image URL formatting.

## Overview
The Households endpoint allows users to manage household groups within the Neatly backend API. This feature enables creating, updating, and deleting households, as well as handling members and invite codes for collaboration. It supports organizing shared data like tasks and events, promoting efficient group management and access control. Benefits include streamlined collaboration, personalized active household settings, and secure invitation mechanisms.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Households feature. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The user is automatically added as a member and the household is set as active.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**:
  ```jsonc
  {                 // Example request body for creating a household
    "name": "Family Home"  // Required: String, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household successfully created. |
  | 400  | Bad Request   | Household name already exists or invalid input. |

### 2. Get Active Household
- **Description**: Retrieves the currently active household for the user, including details like members and active members.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses authentication data to identify the active household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Active household returned, or null if no household is active. |
  | 403  | Forbidden     | User is not authorized or not a member. |
  | 404  | Not Found     | Active household does not exist. |

### 3. Update Household
- **Description**: Updates the name or active status of the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example**:
  ```jsonc
  {                 // Example request body for updating a household
    "name": "Updated Home Name",  // Optional: String, must be unique if provided, at least 1 character long
    "active": false               // Optional: Boolean, indicates if the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household successfully updated. |
  | 400  | Bad Request   | New name is already taken or invalid input. |
  | 403  | Forbidden     | User is not authorized to update. |
  | 404  | Not Found     | Household does not exist. |

### 4. Delete Household
- **Description**: Deletes the current household, clearing it for all members.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the active household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete. |
  | 404  | Not Found     | Household does not exist. |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**: This endpoint uses multipart/form-data for file uploads. The request body should include a file field named "file".
  ```jsonc
  {                 // Note: This endpoint uses form data, not JSON. Example for clarity:
    "file": <file>  // Required: Image file, must be a valid image format
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image successfully uploaded or updated. |
  | 403  | Forbidden     | User is not authorized to update. |
  | 404  | Not Found     | Household does not exist. |

### 6. Delete Household Image
- **Description**: Removes the image associated with the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the active household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image successfully deleted. |
  | 400  | Bad Request   | No image exists to delete. |
  | 403  | Forbidden     | User is not authorized to delete. |
  | 404  | Not Found     | Household does not exist. |

### 7. Search Households
- **Description**: Searches for households the user is a member of using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**:
  ```jsonc
  {                 // Example request body for searching households
    "id": 123,      // Optional: Integer, filters by specific household ID
    "name": "Home", // Optional: String, filters by household name, at least 1 character long
    "active": true  // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned. |
  | 404  | Not Found     | No households match the search criteria, especially if filtering by ID. |

### 8. Leave Household
- **Description**: Removes the current user from the household they are actively in.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as the endpoint uses the authenticated user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User successfully removed from household. |
  | 400  | Bad Request   | User is not in the household. |
  | 403  | Forbidden     | User is not authorized. |
  | 404  | Not Found     | Household or user not found. |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member successfully removed. |
  | 400  | Bad Request   | Member is not in the household. |
  | 403  | Forbidden     | User is not authorized to remove members. |
  | 404  | Not Found     | Household or member not found. |

### 10. Add Managed Member to Household
- **Description**: Adds a managed member to the current household, setting it as active for them if applicable.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the managed member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member successfully added. |
  | 400  | Bad Request   | Managed member is already in the household. |
  | 403  | Forbidden     | User is not authorized or not a manager. |
  | 404  | Not Found     | Household or managed member not found. |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with an expiration date.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully. |
  | 400  | Bad Request   | Invalid invite type or other errors. |

### 12. List Invite Codes
- **Description**: Lists all invite codes of a specified type for the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned. |
  | 404  | Not Found     | No invite codes found or household not found. |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed, as the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully. |
  | 400  | Bad Request   | Invalid or expired code, or self-association attempt. |
  | 404  | Not Found     | Inviting household not found. |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household and sets it as active if not already set.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed, as the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | User joined household successfully. |
  | 400  | Bad Request   | Invalid or expired code, or user already in household. |
  | 404  | Not Found     | Household not found. |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an invite code for the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example**:
  ```jsonc
  {                 // Example request body for editing an invite code
    "expires_at": "2025-09-01T00:00:00Z",  // Optional: Datetime string for new expiration
    "used": true                           // Optional: Boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully. |
  | 404  | Not Found     | Invite code not found. |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed, as the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully. |
  | 404  | Not Found     | Invite code not found. |

## Error Handling
Common errors when using the Households endpoints include authentication issues, invalid input, and resource not found scenarios. Here are troubleshooting steps:
- **403 Forbidden**: Ensure the user is logged in and has the correct household selected. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication verification.
- **404 Not Found**: Verify that the household or member ID exists. Use the search endpoint to confirm available households.
- **400 Bad Request**: Validate input data, such as ensuring household names are unique and meet length constraints. Review request body examples for required fields.
- **General Network Errors**: Confirm API connectivity and check for any middleware issues, such as cookie settings in production environments.

## Tips and Tricks
- Always use the search endpoint to list households before performing actions to avoid not found errors.
- When managing members, leverage invite codes for secure additions rather than direct ID-based methods to handle permissions automatically.
- For image uploads, ensure files are in a supported format to prevent failures; test with small files first.
- Monitor response schemas for changes, as updates may add fields like active members, requiring adjustments in data handling.
- Use the active household endpoints consistently to maintain context, reducing the need for repeated household selections.