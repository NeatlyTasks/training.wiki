- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Join Household](#7-join-household)
  - [8. Add Member to Household](#8-add-member-to-household)
  - [9. Leave Household](#9-leave-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Households endpoint allows users to manage household data in the Neatly backend API. This includes creating, updating, searching, and handling members and images for households. Using this endpoint helps organize shared resources and user access in a structured way, promoting collaboration and data integrity.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with households. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Household

- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: The request body is required and must contain the household name. Below is an example in JSON format:
  ```jsonc
  {
    "name": "Family Home" // Required: The name of the household, must be unique and at least 1 character long.
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully |
  | 400  | Bad Request   | Household name already exists |

### 2. Update Household

- **Description**: Updates an existing household's details, such as its name or active status. Only the current household associated with the user can be updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**: The request body is required but allows partial updates. Fields not provided will not be changed. Example:
  ```jsonc
  {
    "name":   "Updated Name", // Required: New name for the household, must be unique if provided, and at least 1 character long.
    "active": true            // Optional: Whether the household is active; if omitted, the field is not updated.
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully |
  | 400  | Bad Request   | New household name already exists or invalid input |
  | 403  | Forbidden     | User is not authorized to update the household |
  | 404  | Not Found     | Household not found |

### 3. Upload Household Image

- **Description**: Uploads or updates an image for the current household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**: This endpoint uses multipart/form-data for file uploads, not JSON. Send a file with the field name "file". No JSON body is needed, but the file must be provided. For example, use a tool like curl to send a file:
  - Field: `file` (required, image file).
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully |
  | 400  | Bad Request   | Invalid file or other error |
  | 403  | Forbidden     | User is not authorized to update the household |
  | 404  | Not Found     | Household not found |

### 4. Delete Household Image

- **Description**: Deletes the image associated with the current household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the current household context.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully |
  | 400  | Bad Request   | No image exists to delete |
  | 403  | Forbidden     | User is not authorized to delete the image |
  | 404  | Not Found     | Household not found |

### 5. Delete Household

- **Description**: Deletes an entire household by its ID. Only members of the household can perform this action.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete the household |
  | 404  | Not Found     | Household not found |

### 6. Search Households

- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: The request body is optional; if provided, it contains search filters. Example:
  ```jsonc
  {
    "id":     123,               // Optional: Household ID to search for a specific household.
    "name":   "Home Search",     // Optional: Household name to filter results.
    "active": true               // Optional: Filter by active status.
  }
  ```
  If no filters are provided, it returns all households the user is a member of.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households found and returned |
  | 404  | Not Found     | No households match the search criteria (e.g., specific ID not found) |

### 7. Join Household

- **Description**: Allows a user to join a household by its ID. The user is added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is provided in the path and the current user is added by default.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | User joined the household successfully |
  | 400  | Bad Request   | User is already a member of the household |
  | 404  | Not Found     | Household or user not found |

### 8. Add Member to Household

- **Description**: Adds a member to the current household by their ID. If no member ID is provided, it may default to the current user in some contexts, but typically requires an ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members
  ```
- **Request Body Example**: The request body is optional but should contain the member ID if adding another user. Example:
  ```jsonc
  {
    "member_id": 456 // Optional: ID of the member to add; if omitted, behavior may vary, but typically requires specification.
  }
  ```
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member added successfully |
  | 400  | Bad Request   | Member is already in the household or invalid input |
  | 403  | Forbidden     | User is not authorized to add members |
  | 404  | Not Found     | Household or member not found |

### 9. Leave Household

- **Description**: Allows the current user to remove themselves from the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed, as it operates on the current user and household.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully |
  | 403  | Forbidden     | User is not authorized or not a member |
  | 404  | Not Found     | Household or user not found |

### 10. Remove Member from Household

- **Description**: Removes a specified member from the current household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:

  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully |
  | 400  | Bad Request   | Member is not in the household |
  | 403  | Forbidden     | User is not authorized to remove members |
  | 404  | Not Found     | Household or member not found |

## Error Handling

Common errors when using the Households endpoint include authentication issues, invalid input, and resource not found scenarios. For example:

- **400 Bad Request**: Occurs when input data violates constraints, such as a duplicate household name or invalid JSON. To troubleshoot, verify that all required fields are provided and meet the specified constraints (e.g., string length). Check the response detail for specific error messages.

- **403 Forbidden**: Happens when the user lacks permission, such as not being a member of the household. Ensure the user is authenticated and has the correct household selected. Refer to the Security Guide for authentication troubleshooting.

- **404 Not Found**: Indicates that a household or member with the specified ID does not exist. Confirm the ID is correct and that the resource has not been deleted. Use the search endpoint to verify available households.

Always handle HTTP status codes in your application and parse the response body for detailed error information to guide debugging.

## Tips and Tricks

- **Authentication Management**: Always ensure the user is logged in before making requests. For endpoints requiring a household, select the correct household context in advance to avoid 403 errors.

- **Idempotency and Safety**: Use PUT or DELETE methods for updates and removals, as they are idempotent where appropriate. For example, attempting to delete a non-existent image may return an error, so check for existence first if needed.

- **Efficient Searching**: Leverage the search endpoint with filters to minimize data transfer. If searching by ID, expect a single result; otherwise, use name or active status for broader queries.

- **File Uploads**: When uploading images, use multipart/form-data and ensure the file is in an accepted format (e.g., JPEG, PNG). Test with tools like Postman or curl for reliability.

- **Best Practices**: Validate input data client-side to reduce error rates. When adding or removing members, confirm relationships to prevent unauthorized actions. Monitor response codes to handle failures gracefully in your application.