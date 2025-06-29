## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint in the Neatly backend API enables users to manage household-related data, such as creating and updating households, handling members, and managing images. This functionality supports shared access and organization, making it easier to collaborate on group activities. All endpoints require authentication; refer to the [Authentication Guide] for details on logging in and accessing the API.

## Endpoints

This section details the available endpoints for household management. Each endpoint is listed with its HTTP method, path, authentication requirements, description, request body (if applicable), and possible HTTP response codes.

### 1. Create Household
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "My Family Home"  // Required: The name of the household, must be unique
  }
  ```
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully |
  | 400  | Bad Request   | Household name already exists |

### 2. Update Household
- **HTTP Method and Path**:
  ```
  PUT /households
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Updates an existing household's name or active status. Only the provided fields are changed, and the user must be a member of the household.
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "Updated Home Name",  // Optional: New name for the household, must be unique if provided
    "active": true                // Optional: Set the household's active status
  }
  ```
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully |
  | 400  | Bad Request   | New household name already exists or invalid input |
  | 403  | Forbidden     | User is not authorized to update this household |
  | 404  | Not Found     | Household not found |

### 3. Upload Household Image
- **HTTP Method and Path**:
  ```
  POST /households/image
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Uploads or updates an image for the household. The user must be a member of the household. This endpoint typically handles file uploads, so the request body is not JSON-based.
- **Request Body**: No JSON request body; use a multipart/form-data request to upload an image file.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully |
  | 403  | Forbidden     | User is not authorized to update this household |
  | 404  | Not Found     | Household not found |

### 4. Delete Household Image
- **HTTP Method and Path**:
  ```
  DELETE /households/image
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Deletes the image associated with the household. The user must be a member of the household. If no image exists, an error may occur.
- **Request Body**: No request body needed.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully |
  | 400  | Bad Request   | No image exists for the household |
  | 403  | Forbidden     | User is not authorized to delete this household image |
  | 404  | Not Found     | Household not found |

### 5. Delete Household
- **HTTP Method and Path**:
  ```
  DELETE /households/{household_id}
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Deletes a specific household. The user must be a member of the household to perform this action.
- **Request Body**: No request body needed.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully |
  | 403  | Forbidden     | User is not authorized to delete this household |
  | 404  | Not Found     | Household not found |

### 6. Search Households
- **HTTP Method and Path**:
  ```
  POST /households/search
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status. Returns all matching households or a single one if an ID is specified.
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id": 123,                  // Optional: Specific household ID to search for
    "name": "Family",           // Optional: Partial or full name to match
    "active": true              // Optional: Filter by active status
  }
  ```
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households found and returned |
  | 404  | Not Found     | No households match the search criteria, especially if searching by ID |

### 7. Join Household
- **HTTP Method and Path**:
  ```
  POST /households/join/{household_id}
  ```
- **Authentication**: Requires the user to be logged in.
- **Description**: Allows the authenticated user to join a specific household by providing the household ID.
- **Request Body**: No request body needed; the current user is added by default.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | User joined the household successfully |
  | 400  | Bad Request   | User is already a member of the household |
  | 404  | Not Found     | Household or user not found |

### 8. Add Member to Household
- **HTTP Method and Path**:
  ```
  POST /households/members
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Adds a member (specified by ID) to the household. If no member ID is provided, it may default to adding another user, but typically requires an ID. The authenticated user must be part of the household.
- **Request Body Example** (JSON):
  ```jsonc
  {
    "member_id": 456           // Optional: ID of the member to add; if omitted, behavior may vary
  }
  ```
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member added successfully |
  | 400  | Bad Request   | Member is already in the household or invalid input |
  | 403  | Forbidden     | User is not authorized to add members |
  | 404  | Not Found     | Household or member not found |

### 9. Leave Household
- **HTTP Method and Path**:
  ```
  DELETE /households/members/me
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes the authenticated user from the household. The user must be a member to perform this action.
- **Request Body**: No request body needed.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully |
  | 403  | Forbidden     | User is not authorized or not a member |
  | 404  | Not Found     | Household or user not found |

### 10. Remove Member from Household
- **HTTP Method and Path**:
  ```
  DELETE /households/members/{member_id}
  ```
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes a specified member from the household. The authenticated user must be part of the household to perform this action.
- **Request Body**: No request body needed.
- **HTTP Response Codes**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully |
  | 400  | Bad Request   | Member is not in the household |
  | 403  | Forbidden     | User is not authorized to remove members |
  | 404  | Not Found     | Household or member not found |

## Error Handling
When using the Households endpoints, you may encounter HTTP error codes indicating issues with your request. Common errors include:

- **400 Bad Request**: This occurs due to invalid input, such as a duplicate household name or attempting to add a member who is already part of the household. To troubleshoot, verify the request body for accuracy and ensure all constraints (e.g., uniqueness) are met.
  
- **403 Forbidden**: This indicates a lack of permission, often because the user is not a member of the household. Ensure you are authenticated and have the necessary access; check your household membership before retrying.

- **404 Not Found**: This error means the requested resource, such as a household or member, does not exist. Confirm the IDs or names in your request and use the search endpoint to verify available resources.

Always review the response details for specific error messages, which provide clues for resolution. If issues persist, ensure your authentication token is valid and up-to-date.

## Tips and Tricks
- **Authentication Management**: Always confirm you are logged in before making requests. For endpoints requiring a selected household, ensure your access token includes the household ID to avoid permission errors.
  
- **Best Practices for Requests**: Use unique names when creating or updating households to prevent conflicts. For search operations, start with broad queries and refine filters to efficiently find resources.
  
- **Handling Membership**: When adding or removing members, double-check member IDs to avoid "not found" errors. Consider using the search endpoint first to list households and members for verification.
  
- **Error Prevention**: Test requests in a development environment to handle potential issues like invalid inputs. Monitor response codes to iteratively improve your API usage.