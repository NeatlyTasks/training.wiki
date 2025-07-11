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
  - [9. Add Managed Member to Household](#9-add-managed-member-to-household)
  - [10. Generate Invite Code](#10-generate-invite-code)
  - [11. List Invite Codes](#11-list-invite-codes)
  - [12. Redeem Association Invite Code](#12-redeem-association-invite-code)
  - [13. Redeem Member Invite Code](#13-redeem-member-invite-code)
  - [14. Edit Invite Code](#14-edit-invite-code)
  - [15. Delete Invite Code](#15-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes changes to the Households API based on the last 3 commits that modified the API or schema files. Changes are presented in reverse chronological order, focusing on aspects that may affect API usage.

- **July 11, 2025**:
  - Updated documentation for the create household endpoint to improve clarity; no functional changes to the API.

No recent changes to the Households API or schema in the other reviewed commits.

## Overview
The Households endpoint allows users to manage household groups within the Neatly backend API. This includes creating, updating, and deleting households, as well as handling members, images, and invite codes. It supports features like searching for households, adding or removing members, and associating households, making it easier to organize shared resources and collaborate.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available for the Households API. Endpoints are listed in a logical order, and each includes a description, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: The request body must include a JSON object with the household details. The `name` field is required.
  ```jsonc
  {
    "name": "Example Household"  // Required; string with minimum length of 1
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully. |
  | 400  | Bad Request   | Household name already exists. |

### 2. Update Household
- **Description**: Updates an existing household's name or active status. Only the provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**: The request body is optional and can include any combination of updatable fields. All fields are optional.
  ```jsonc
  {
    "name":   "Updated Household Name",  // Optional; string with minimum length of 1
    "active": true                       // Optional; boolean indicating active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully. |
  | 400  | Bad Request   | New household name already exists or invalid input. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for the household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**: The request body uses multipart/form-data for file uploads. The `file` field is required.
  - Note: This endpoint expects a file upload, not JSON. The example below illustrates the form data structure.
  ```jsonc
  {
    "file": <file_upload>  // Required; the image file to upload (e.g., JPEG, PNG)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 4. Delete Household Image
- **Description**: Removes the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the current household context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully. |
  | 400  | Bad Request   | No image exists to delete. |
  | 403  | Forbidden     | User is not authorized to delete this household image. |
  | 404  | Not Found     | Household not found. |

### 5. Delete Household
- **Description**: Deletes an entire household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully. |
  | 403  | Forbidden     | User is not authorized to delete this household. |
  | 404  | Not Found     | Household not found. |

### 6. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: The request body is optional and can include filters. If no filters are provided, it returns all households the user is a member of.
  ```jsonc
  {
    "id":     123,                   // Optional; positive integer for household ID
    "name":   "Search Term",         // Optional; string with minimum length of 1
    "active": true                   // Optional; boolean for active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching households returned. |
  | 404  | Not Found     | Household not found when searching by ID. |

### 7. Leave Household
- **Description**: Allows the authenticated user to remove themselves from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully. |
  | 400  | Bad Request   | User is not in the household. |
  | 403  | Forbidden     | User is not authorized to leave this household. |
  | 404  | Not Found     | Household or member not found. |

### 8. Remove Member from Household
- **Description**: Removes a specified member from a household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully. |
  | 400  | Bad Request   | Member is not in the household. |
  | 403  | Forbidden     | User is not authorized to remove members. |
  | 404  | Not Found     | Household or member not found. |

### 9. Add Managed Member to Household
- **Description**: Adds a member managed by the authenticated user to the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member added successfully. |
  | 400  | Bad Request   | Managed member is already in the household. |
  | 403  | Forbidden     | User is not authorized to add this member. |
  | 404  | Not Found     | Household or managed member not found. |

### 10. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a specified type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the invite type is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully. |

### 11. List Invite Codes
- **Description**: Retrieves a list of invite codes for the current household by type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned. |

### 12. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully. |
  | 400  | Bad Request   | Invalid or expired invite code, or attempting self-association. |
  | 404  | Not Found     | Inviting household not found. |

### 13. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the code is in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully. |
  | 400  | Bad Request   | Invalid or expired invite code, or user already in household. |
  | 404  | Not Found     | Household not found. |

### 14. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example**: The request body is optional and can include fields to update.
  ```jsonc
  {
    "expires_at": "2025-07-25T12:00:00Z",  // Optional; datetime string for new expiration
    "used":       false                    // Optional; boolean to set used status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully. |
  | 404  | Not Found     | Invite code not found. |

### 15. Delete Invite Code
- **Description**: Deletes a specified invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully. |
  | 404  | Not Found     | Invite code not found. |

## Error Handling
Common errors when using the Households API include authentication issues, invalid input, and authorization problems. Here are some troubleshooting steps tailored to household management:

- **404 Not Found**: This often occurs if the household or member ID does not exist. Verify the IDs in your request and ensure they are correct. Check if the household has been deleted recently.
- **403 Forbidden**: Indicates a lack of permission, such as not being a member of the household or not having the right to perform an action (e.g., adding or removing members). Ensure the user is authenticated and has the necessary household context.
- **400 Bad Request**: Typically results from invalid data, like duplicate household names or expired invite codes. Validate input against the schema, and for invite codes, confirm they are current and unused.
- **Authentication Errors**: If responses indicate login issues, refer to the [Security Guide](Endpoint-Guide-[Security]) for steps to verify authentication. Common causes include expired sessions or missing household selection.
- **General Troubleshooting**: Always check response details for specific error messages. For file uploads (e.g., images), ensure the file format is supported and the request uses the correct content type (multipart/form-data).

## Tips and Tricks
- **Efficient Searching**: Use the search endpoint with filters to quickly find specific households. Omitting all filters returns all households you are a member of, which is useful for listing options.
- **Invite Code Management**: Generate invite codes with appropriate types (e.g., association or member) and set expiration times to control access. Regularly list and delete unused codes to maintain security.
- **Household Updates**: When updating households, only include changed fields in the request body to avoid unnecessary data transfers and potential errors.
- **Image Handling**: Ensure images are optimized for size before uploading to improve performance. After deleting an image, confirm the update by retrieving household details.
- **Best Practices**: Always handle errors gracefully in your application by parsing response details. For multi-user scenarios, use invite codes for controlled access rather than direct ID-based additions to enhance security.