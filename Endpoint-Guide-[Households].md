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
This section summarizes the key changes to the Households API based on the last three commits that affected the relevant files. Changes are presented in reverse chronological order, focusing on modifications that impact how users interact with the API.

- **August 24, 2025**:
  - Added the "active_members" field to response schemas for endpoints like create household, get active household, and update household. **Breaking Change:** Frontends must be updated to handle this new field in responses.
  - Modified the create household endpoint to automatically set the new household as active for the user.
  - Updated member management endpoints (e.g., remove member, add managed member) to include logic for handling active household settings.
  - Changed the redeem member invite code endpoint to set the household as active if no active household is set for the user.

- **August 8, 2025**:
  - Updated the secure flag for access token cookies in the create household endpoint to depend on environment settings, improving security handling.

- **August 8, 2025**:
  - Simplified the image_url field in household responses to use a string format, ensuring consistent handling across endpoints.

## Overview
The Households endpoint enables users to manage household groups, facilitating collaboration on shared resources and activities. This includes creating and modifying households, managing members, and handling invite codes for joining or associating households. Benefits include organized group management, improved access control, and seamless integration with other features. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Households API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The user is automatically added as a member and the household is set as active.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: The request body is in JSON format and requires a name for the household.
  ```jsonc
  {                 // Example request body
    "name": "Family Home"  // Required: String, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Household created successfully. |
  | 400  | Bad Request       | Household name already exists or invalid input. |

### 2. Get Active Household
- **Description**: Retrieves the currently active household for the user, including details like members and active members.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input parameters.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Active household returned, or null if no household is active. |
  | 403  | Forbidden         | User is not authorized or household not found. |
  | 404  | Not Found         | Active household does not exist. |

### 3. Update Household
- **Description**: Updates the details of the active household, such as its name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example**: The request body is optional and can include fields to update.
  ```jsonc
  {                           // Example request body
    "name": "Updated Home",   // Optional: String, must be unique and at least 1 character long if provided
    "active": false           // Optional: Boolean, indicates if the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Household updated successfully. |
  | 400  | Bad Request       | New name is already taken or invalid input. |
  | 403  | Forbidden         | User is not authorized to update the household. |
  | 404  | Not Found         | Household not found. |

### 4. Delete Household
- **Description**: Deletes the active household and clears it as active for all members.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input parameters.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Household deleted successfully. |
  | 403  | Forbidden         | User is not authorized to delete the household. |
  | 404  | Not Found         | Household not found. |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body**: No JSON request body is used; instead, send a multipart/form-data request with a file. This is because the endpoint handles file uploads directly.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Image uploaded successfully. |
  | 403  | Forbidden         | User is not authorized to update the household image. |
  | 404  | Not Found         | Household not found. |

### 6. Delete Household Image
- **Description**: Removes the image associated with the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as this endpoint does not accept any input parameters.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Image deleted successfully. |
  | 400  | Bad Request       | No image exists to delete. |
  | 403  | Forbidden         | User is not authorized to delete the household image. |
  | 404  | Not Found         | Household not found. |

### 7. Search Households
- **Description**: Searches for households that the user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: The request body is optional and can include filters for searching.
  ```jsonc
  {                         // Example request body
    "id": 123,              // Optional: Integer, filters by household ID
    "name": "Home",         // Optional: String, filters by household name
    "active": true          // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching households returned. |
  | 404  | Not Found         | Household not found if searching by ID. |

### 8. Leave Household
- **Description**: Allows the user to remove themselves from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as this endpoint operates on the current user.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | User left the household successfully. |
  | 403  | Forbidden         | User is not authorized or not a member. |
  | 404  | Not Found         | Household or member not found. |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household and clears it as their active household if applicable.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Member removed successfully. |
  | 400  | Bad Request       | Member is not in the household. |
  | 403  | Forbidden         | User is not authorized to remove members. |
  | 404  | Not Found         | Household or member not found. |

### 10. Add Managed Member to Household
- **Description**: Adds a managed member to the active household and sets it as their active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the managed member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Managed member added successfully. |
  | 400  | Bad Request       | Managed member is already in the household. |
  | 403  | Forbidden         | User is not authorized to add the member. |
  | 404  | Not Found         | Household or managed member not found. |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a default expiration.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Invite code generated successfully. |
  | 403  | Forbidden         | User is not authorized. |

### 12. List Invite Codes
- **Description**: Retrieves a list of invite codes for the active household by type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of invite codes returned. |
  | 403  | Forbidden         | User is not authorized. |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate the active household with another household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed, as the code is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Households associated successfully. |
  | 400  | Bad Request       | Invalid or expired invite code, or attempting self-association. |
  | 404  | Not Found         | Inviting household not found. |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household and sets it as active if not already set.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed, as the code is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Joined household successfully. |
  | 400  | Bad Request       | Invalid or expired invite code, or user already in household. |
  | 404  | Not Found         | Household not found. |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example**: The request body can include optional fields to update.
  ```jsonc
  {                               // Example request body
    "expires_at": "2025-09-01T00:00:00Z",  // Optional: Datetime string for new expiration
    "used": true                      // Optional: Boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Invite code updated successfully. |
  | 404  | Not Found         | Invite code not found. |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed, as the code is provided in the path.
- **HTTP Responses**:
  | Code | Name               | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Invite code deleted successfully. |
  | 404  | Not Found         | Invite code not found. |

## Error Handling
Common errors when using the Households API include authentication issues, invalid inputs, and resource not found scenarios. Here are some troubleshooting steps tailored to this feature:

- **403 Forbidden**: This often occurs if the user is not logged in or does not have the correct household selected. Ensure the user is authenticated and has an active household set. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication troubleshooting.
- **404 Not Found**: Indicates that the household or member does not exist. Verify the IDs or names used in requests and ensure the user is part of the household.
- **400 Bad Request**: Typically due to invalid data, such as duplicate household names or expired invite codes. Validate input data against the schema and ensure invite codes are current.
- **General Tips**: Always handle errors gracefully in your application by checking response codes and details. If frequent errors occur, review the user's permissions and active household status.

## Tips and Tricks
- **Best Practices for Household Management**: Always set an active household before performing operations that require it, to avoid 403 errors. Use search endpoints to list available households before updating or deleting.
- **Invite Code Usage**: Generate invite codes with appropriate types (e.g., member or association) and share them securely. Monitor expiration dates and update or delete codes as needed to maintain security.
- **Image Handling**: When uploading images, ensure the file is in a supported format to avoid issues. Use the delete image endpoint to remove unused images and free up storage.
- **Efficiency**: For bulk operations like adding members, consider using managed member endpoints if applicable, but always verify user relationships to prevent authorization errors.