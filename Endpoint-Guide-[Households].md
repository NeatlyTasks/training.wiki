## Table of Contents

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

## Overview

The Households endpoint allows users to manage household entities in the Neatly backend API. This includes creating, updating, and deleting households, as well as handling members, images, and invite codes for collaboration. Benefits include streamlined organization of group data, secure member management, and features for associating households or inviting new members.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household

- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households
  ```
- **Request body example**: A JSON object is required. The example below shows the structure with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "name": "Family Home"  // Required: The name of the household. Must be unique and at least 1 character long.
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully |
  | 400  | Bad Request   | Household name already exists |

### 2. Update Household

- **Description**: Updates an existing household's name or active status. Only the provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /households
  ```
- **Request body example**: A JSON object is required. Fields are optional, as shown in the example with comments.
  ```jsonc
  {
    "name":   "Updated Name",       // Optional: The new name of the household. Must be unique and at least 1 character long if provided.
    "active": true                  // Optional: The new active status of the household (boolean).
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully |
  | 400  | Bad Request   | New household name already exists |
  | 403  | Forbidden     | User is not authorized to update this household |
  | 404  | Not Found     | Household not found |

### 3. Upload Household Image

- **Description**: Uploads or updates an image for a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/image
  ```
- **Request body example**: No JSON request body is used. Instead, the request should use multipart/form-data with a field named "file" containing the image file. This format is necessary for file uploads.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully |
  | 403  | Forbidden     | User is not authorized to update this household |
  | 404  | Not Found     | Household not found |

### 4. Delete Household Image

- **Description**: Deletes the image associated with a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/image
  ```
- **Request body example**: No request body is needed, as this operation does not require any input data.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully |
  | 400  | Bad Request   | No image exists for the household |
  | 403  | Forbidden     | User is not authorized to delete this household image |
  | 404  | Not Found     | Household not found |

### 5. Delete Household

- **Description**: Deletes an existing household entirely.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request body example**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete this household |
  | 404  | Not Found     | Household not found |

### 6. Search Households

- **Description**: Searches for households that the authenticated user is a member of, using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households/search
  ```
- **Request body example**: A JSON object is required. Fields are optional, as shown in the example with comments.
  ```jsonc
  {
    "id":     123,                  // Optional: The ID of the household to search for (positive integer).
    "name":   "Search Name",        // Optional: The name of the household to search for. Must be at least 1 character long if provided.
    "active": true                  // Optional: The active status to filter by (boolean).
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households found and returned |
  | 404  | Not Found     | Household not found if searching by specific ID |

### 7. Leave Household

- **Description**: Removes the authenticated user from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/members/me
  ```
- **Request body example**: No request body is needed, as this operation applies to the current user.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User removed from household successfully |
  | 400  | Bad Request   | User is not in the household |
  | 403  | Forbidden     | User is not authorized to leave this household |
  | 404  | Not Found     | Household or member not found |

### 8. Remove Member from Household

- **Description**: Removes another member from a household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request body example**: No request body is needed, as the member ID is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully |
  | 400  | Bad Request   | Member is not in the household |
  | 403  | Forbidden     | User is not authorized to remove members from this household |
  | 404  | Not Found     | Household or member not found |

### 9. Add Managed Member

- **Description**: Adds a managed member to the current household. The authenticated user must be a manager of the specified member.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request body example**: No request body is needed, as the managed member ID is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member added successfully |
  | 400  | Bad Request   | Managed member is already in the household |
  | 403  | Forbidden     | User is not authorized to add this managed member or not a member of the household |
  | 404  | Not Found     | Household or managed member not found |

### 10. Generate Invite Code

- **Description**: Generates an invite code for associating households or inviting members. The invite type is specified in the URL.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request body example**: No request body is needed, as the invite type is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully |
  | 403  | Forbidden     | User is not authorized to generate invite codes for this household |
  | 404  | Not Found     | Household not found |

### 11. List Invite Codes

- **Description**: Lists all invite codes of a specified type for the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request body example**: No request body is needed, as this is a GET request and the invite type is in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite codes listed successfully |
  | 403  | Forbidden     | User is not authorized to view invite codes for this household |
  | 404  | Not Found     | Household not found |

### 12. Redeem Association Invite Code

- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request body example**: No request body is needed, as the invite code is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully |
  | 400  | Bad Request   | Invalid or expired invite code, or cannot associate with own household |
  | 403  | Forbidden     | User is not authorized to redeem this invite code |
  | 404  | Not Found     | Inviting household not found |

### 13. Redeem Member Invite Code

- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households/join/{code}
  ```
- **Request body example**: No request body is needed, as the invite code is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully |
  | 400  | Bad Request   | Invalid or expired invite code, or member already in household |
  | 404  | Not Found     | Household not found |

### 14. Edit Invite Code

- **Description**: Edits an invite code's expiration date or used status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request body example**: A JSON object is required. Fields are optional, as shown in the example with comments.
  ```jsonc
  {
    "expires_at": "2023-12-31T23:59:59Z",  // Optional: The new expiration date and time in ISO 8601 format.
    "used":       false                    // Optional: The new used status (boolean).
  }
  ```
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully |
  | 403  | Forbidden     | User is not authorized to edit this invite code |
  | 404  | Not Found     | Invite code not found |

### 15. Delete Invite Code

- **Description**: Deletes a specified invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request body example**: No request body is needed, as the invite code is provided in the URL path.
- **HTTP responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete this invite code |
  | 404  | Not Found     | Invite code not found |

## Error Handling

- Common errors include authentication failures (e.g., 401 Unauthorized or 403 Forbidden), which often indicate that the user is not logged in or lacks permission. Check authentication status and ensure the user has selected a household where required.
- Resource not found errors (404) may occur if the household ID, member ID, or invite code does not exist. Verify all IDs and codes before making requests.
- Bad request errors (400) can result from invalid input, such as duplicate names or expired codes. Validate input data against the schema constraints and handle edge cases like empty fields.
- For troubleshooting, review the response details for specific error messages, ensure proper formatting of request bodies, and confirm that the user has the necessary permissions or roles.

## Tips and Tricks

- Always provide unique household names to avoid conflicts and 400 errors.
- Use the search endpoint to efficiently filter households without retrieving all data.
- When handling invite codes, store them securely and check expiration dates to prevent invalid redemptions.
- For image uploads, ensure the file is in a supported format and size to avoid processing issues.
- Test endpoints with optional fields by omitting them in the request body to understand default behaviors.
- Monitor response codes closely to handle scenarios like unauthorized access or not found errors gracefully in your application.