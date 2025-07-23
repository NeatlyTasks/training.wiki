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
This section summarizes the most recent changes to the Households API based on the last three commits that modified the API and schema files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **July 22, 2025**:
  - Minor update to the Pydantic model configuration in the Household schema; no changes to API usage or behavior.
- **July 11, 2025**:
  - Minor docstring update in the create household endpoint; no functional changes.
  - Minor docstring update in the Household create schema; no impact on API requests or responses.
- **July 10, 2025**:
  - Added a new endpoint for adding managed members to a household.

No breaking changes were introduced in these commits that require updates to API consumers.

## Overview
The Households endpoint enables users to manage household groups, facilitating collaboration by organizing members, resources, and associations. This includes creating households, updating details, managing memberships, and handling invite codes for joining or associating households. Benefits include streamlined group management and secure sharing of data.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available in the Households API. Endpoints are listed in a logical order, with descriptions, authentication requirements, HTTP method and path, request body examples (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: The request body is required and must include the household name. Below is an example in JSON with comments:
  ```jsonc
  {
    "name": "Family Home"  // Required; string with minimum length of 1; must be unique
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Household created successfully |
  | 400  | Bad Request       | Household name already exists |

### 2. Update Household
- **Description**: Updates the details of an existing household, such as its name or active status, for the household the user is currently associated with.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**: The request body is optional; only provided fields are updated. Below is an example in JSON with comments:
  ```jsonc
  {
    "name":   "Updated Home"  // Optional; string with minimum length of 1; must be unique if provided
    "active": true            // Optional; boolean indicating if the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Household updated successfully |
  | 400  | Bad Request       | New household name already exists or invalid input |
  | 403  | Forbidden         | User is not authorized to update the household |
  | 404  | Not Found         | Household not found |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for the household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**: The request body uses multipart/form-data for file upload. The schema includes a file field. Below is an example representation:
  - No JSON body; instead, send a multipart form with a file. The field name is "file", and it must be an image file.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Image uploaded successfully |
  | 403  | Forbidden         | User is not authorized to update the household image |
  | 404  | Not Found         | Household not found |

### 4. Delete Household Image
- **Description**: Removes the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example**: No request body is needed as this endpoint operates on the current household context.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Image deleted successfully |
  | 400  | Bad Request       | No image exists to delete |
  | 403  | Forbidden         | User is not authorized to delete the household image |
  | 404  | Not Found         | Household not found |

### 5. Delete Household
- **Description**: Deletes an existing household by ID. This action removes the household and its associations.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Household deleted successfully |
  | 403  | Forbidden         | User is not authorized to delete the household |
  | 404  | Not Found         | Household not found |

### 6. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: The request body is optional; if provided, it contains filters. Below is an example in JSON with comments:
  ```jsonc
  {
    "id":     123          // Optional; positive integer for household ID
    "name":   "Home"       // Optional; string with minimum length of 1 for household name
    "active": true         // Optional; boolean for active status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching households returned |
  | 404  | Not Found         | Household not found if searching by ID |

### 7. Leave Household
- **Description**: Removes the authenticated user from the household they are currently associated with.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | User left the household successfully |
  | 403  | Forbidden         | User is not authorized or not a member |
  | 404  | Not Found         | Household or member not found |

### 8. Remove Member from Household
- **Description**: Removes a specified member from the household by member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Member removed successfully |
  | 400  | Bad Request       | Member is not in the household |
  | 403  | Forbidden         | User is not authorized to remove members |
  | 404  | Not Found         | Household or member not found |

### 9. Add Managed Member
- **Description**: Adds a managed member to the household the user is currently associated with. The user must be a manager of the specified member.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body Example**: No request body is needed as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Managed member added successfully |
  | 400  | Bad Request       | Managed member is already in the household |
  | 403  | Forbidden         | User is not authorized to add the member |
  | 404  | Not Found         | Household or managed member not found |

### 10. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a specified invite type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body Example**: No request body is needed as the invite type is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Invite code generated successfully |
  | 403  | Forbidden         | User is not authorized |

### 11. List Invite Codes
- **Description**: Lists all invite codes of a specified type for the household the user is associated with.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of invite codes returned |
  | 403  | Forbidden         | User is not authorized |

### 12. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body Example**: No request body is needed as the code is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Households associated successfully |
  | 400  | Bad Request       | Invalid or expired invite code, or self-association attempt |
  | 403  | Forbidden         | User is not authorized |
  | 404  | Not Found         | Inviting household not found |

### 13. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body Example**: No request body is needed as the code is in the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Joined household successfully |
  | 400  | Bad Request       | Invalid or expired invite code, or already a member |
  | 404  | Not Found         | Household not found |

### 14. Edit Invite Code
- **Description**: Updates the expiration or used status of an invite code for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example**: The request body is optional; fields can be provided to update. Below is an example in JSON with comments:
  ```jsonc
  {
    "expires_at": "2025-08-01T00:00:00Z",  // Optional; datetime string for new expiration time
    "used":       false                    // Optional; boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Invite code updated successfully |
  | 404  | Not Found         | Invite code not found |
  | 403  | Forbidden         | User is not authorized |

### 15. Delete Invite Code
- **Description**: Deletes a specified invite code for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Invite code deleted successfully |
  | 404  | Not Found         | Invite code not found |
  | 403  | Forbidden         | User is not authorized |

## Error Handling
Common errors when using the Households API include authentication issues, invalid input, and authorization failures. Here are some examples and troubleshooting steps:
- **400 Bad Request**: Occurs when input is invalid, such as a duplicate household name or expired invite code. Ensure all required fields are provided and values meet constraints (e.g., unique names). Check request body for correctness.
- **403 Forbidden**: Happens when the user lacks permission, such as not being a household member. Verify the user is logged in and has the appropriate household context; ensure they are a member or manager as required.
- **404 Not Found**: Returned when a household, member, or invite code does not exist. Confirm IDs and codes are valid; use the search endpoint to verify existence before operations.
- **General Troubleshooting**: Always include authentication headers. For multi-step processes like invite codes, ensure codes are generated and redeemed in sequence. If errors persist, review response details for specific messages and consult the security guide for authentication setup.

## Tips and Tricks
- Use the search endpoint with filters to efficiently find households without iterating through all possibilities.
- When generating invite codes, note the expiration time to manage validity periods effectively.
- For household management, start with creating a household and then use invite codes for adding members or associations to avoid manual ID-based operations.
- Leverage the update endpoint sparingly, only sending changed fields to minimize data transfer.
- Always handle errors gracefully in your application, parsing response details to provide user-friendly messages.