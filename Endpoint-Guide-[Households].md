## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Leave Household](#7-leave-household)
  - [8. Remove Member from Household](#8-remove-member-from-household)
  - [9. Add Managed Member](#9-add-managed-member)
  - [10. Generate Invite Code](#10-generate-invite-code)
  - [11. List Invite Codes](#11-list-invite-codes)
  - [12. Redeem Association Invite Code](#12-redeem-association-invite-code)
  - [13. Redeem Member Invite Code](#13-redeem-member-invite-code)
  - [14. Edit Invite Code](#14-edit-invite-code)
  - [15. Delete Invite Code](#15-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Households API based on the last 5 commits. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **July 11, 2025**
  - Updated documentation for the create household endpoint; no changes to functionality or user experience.
- **July 10, 2025**
  - Added a new endpoint for adding managed members to a household, allowing managers to include their managed accounts.
- **July 8, 2025**
  - Added new endpoints for managing invite codes, including generation, listing, redemption, editing, and deletion for household association and member joining.
  - **Breaking Change:** Removed the direct household joining endpoint; users must now use invite codes for joining, requiring updates to any dependent code.
- **July 7, 2025**
  - Improved error handling in the search households endpoint for better feedback when no results are found.
- **July 4, 2025**
  - Updated the create household endpoint to automatically trim whitespace from the household name, ensuring cleaner input handling.
  - Added authorization considerations in the delete household endpoint, with no immediate changes to usage.

## Overview
The Households endpoint allows users to manage household groups within the Neatly backend API. This includes creating, updating, and deleting households, as well as handling members and associations. It provides a structured way to organize users and share resources, enhancing collaboration and data management.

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
    "name": "Example Household"  // Required; string with minimum length of 1
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Household created successfully. |
  | 400  | Bad Request      | Invalid input, such as a duplicate household name. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |

### 2. Update Household
- **Description**: Updates an existing household's name or active status. Only the fields provided are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name":   "Updated Name",     // Optional; string with minimum length of 1, if provided
    "active": true                // Optional; boolean, if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Household updated successfully. |
  | 400  | Bad Request      | Invalid input, such as a duplicate name. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a household member. |
  | 404  | Not Found        | Household not found. |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for the household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (JSON): Not applicable; uses multipart/form-data for file upload. The request should include a file part named "file".
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Image uploaded successfully. |
  | 400  | Bad Request      | Invalid file or upload error. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a household member. |
  | 404  | Not Found        | Household not found. |

### 4. Delete Household Image
- **Description**: Removes the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Image deleted successfully. |
  | 400  | Bad Request      | No image exists to delete. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a household member. |
  | 404  | Not Found        | Household not found. |

### 5. Delete Household
- **Description**: Deletes an entire household. This action is permanent and removes all associated data.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Household deleted successfully. |
  | 400  | Bad Request      | Invalid request. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a household member. |
  | 404  | Not Found        | Household not found. |

### 6. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id":     123,                // Optional; positive integer, if provided
    "name":   "Search Term",      // Optional; string with minimum length of 1, if provided
    "active": true                // Optional; boolean, if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | List of matching households returned. |
  | 400  | Bad Request      | Invalid search parameters. |
  | 401  | Unauthorized     | Authentication failed. |
  | 404  | Not Found        | No households found matching the criteria. |

### 7. Leave Household
- **Description**: Allows the authenticated user to remove themselves from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | User left the household successfully. |
  | 400  | Bad Request      | User not in the household. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |
  | 404  | Not Found        | Household or user not found. |

### 8. Remove Member from Household
- **Description**: Removes a specified member from a household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Member removed successfully. |
  | 400  | Bad Request      | Member not in the household. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a household member. |
  | 404  | Not Found        | Household or member not found. |

### 9. Add Managed Member
- **Description**: Adds a managed member (e.g., a dependent account) to the current household. The user must be a manager of the member and part of the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created          | Managed member added successfully. |
  | 400  | Bad Request      | Managed member already in the household. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized or not a manager. |
  | 404  | Not Found        | Household or managed member not found. |

### 10. Generate Invite Code
- **Description**: Generates an invite code for household association or member joining, with an expiration date.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body Example** (JSON): No request body needed; use the path parameter for invite type (e.g., "association" or "member").
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Invite code generated successfully. |
  | 400  | Bad Request      | Invalid invite type. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |

### 11. List Invite Codes
- **Description**: Retrieves a list of invite codes for a specific type (association or member) associated with the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | List of invite codes returned. |
  | 400  | Bad Request      | Invalid invite type. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |
  | 404  | Not Found        | No invite codes found. |

### 12. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body Example** (JSON): No request body needed; provide the code in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Households associated successfully. |
  | 400  | Bad Request      | Invalid or expired code, or self-association attempt. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |
  | 404  | Not Found        | Household not found. |

### 13. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body Example** (JSON): No request body needed; provide the code in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Joined household successfully. |
  | 400  | Bad Request      | Invalid or expired code, or already a member. |
  | 401  | Unauthorized     | Authentication failed. |
  | 404  | Not Found        | Household not found. |

### 14. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "expires_at": "2025-08-01T00:00:00Z",  // Optional; datetime string, if provided
    "used":       true                     // Optional; boolean, if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK               | Invite code updated successfully. |
  | 400  | Bad Request      | Invalid update parameters. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |
  | 404  | Not Found        | Invite code not found. |

### 15. Delete Invite Code
- **Description**: Deletes a specified invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body Example** (JSON): No request body needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content       | Invite code deleted successfully. |
  | 400  | Bad Request      | Invalid request. |
  | 401  | Unauthorized     | Authentication failed. |
  | 403  | Forbidden        | User not authorized. |
  | 404  | Not Found        | Invite code not found. |

## Error Handling
Common errors when using the Households API include authentication issues, authorization failures, and invalid inputs. Here are troubleshooting steps tailored to households:

- **401 Unauthorized**: Ensure the user is logged in. Check authentication credentials and verify that the session is active.
- **403 Forbidden**: Confirm that the user is a member of the household or has the necessary permissions (e.g., manager status for adding managed members). Review household membership before retrying.
- **404 Not Found**: Verify that the household ID, member ID, or invite code exists. Use the search endpoint to confirm availability.
- **400 Bad Request**: Check for invalid data, such as duplicate names, expired codes, or missing required fields. Validate inputs against the schema before sending requests.
- For network or timeout errors, ensure stable connectivity and consider retrying with exponential backoff.

## Tips and Tricks
- Use the search endpoint with filters to efficiently retrieve specific households without scanning all data.
- When generating invite codes, note the expiration date to manage validity periods and avoid user confusion.
- For image uploads, ensure files are in a supported format to prevent bad request errors.
- Always handle cases where a household might not exist by checking responses and providing user-friendly feedback in your application.
- Leverage invite codes for secure household joining and association to maintain data integrity and control access.