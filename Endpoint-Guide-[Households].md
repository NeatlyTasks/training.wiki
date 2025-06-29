## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Household](#1-create-a-household)
  - [2. Update a Household](#2-update-a-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete a Household](#5-delete-a-household)
  - [6. Search Households](#6-search-households)
  - [7. Join a Household](#7-join-a-household)
  - [8. Add Member to Household](#8-add-member-to-household)
  - [9. Leave Household](#9-leave-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household groups within the Neatly backend API. This includes creating, updating, and organizing households, as well as handling members and associated data such as images. By using these endpoints, users can facilitate collaboration, share resources, and maintain organized group structures.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Household
- **Description**: This endpoint enables an authenticated user to create a new household with a unique name. The user is automatically added as a member upon creation.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body**: The request body must include the household name in JSON format. The name is required and must be unique.
  ```jsonc
  {
    "name": "Example Household"  // Required: String, must be at least 1 character long and unique across all households.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household was successfully created. |
  | 400  | Bad Request   | The household name already exists or is invalid. |

### 2. Update a Household
- **Description**: This endpoint allows a user who is a member of a household to update its details, such as the name or active status. Only the provided fields are updated.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body**: The request body should include the fields to update in JSON format. The name field is required in the request, even if not being changed, and the active field is optional.
  ```jsonc
  {
    "name":  "Updated Household Name",  // Required: String, must be at least 1 character long and unique if changed.
    "active": true                      // Optional: Boolean, indicates whether the household is active.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household was successfully updated. |
  | 400  | Bad Request   | The new household name is already taken or invalid. |
  | 403  | Forbidden     | The user is not authorized to update this household. |
  | 404  | Not Found     | The household could not be found. |

### 3. Upload Household Image
- **Description**: This endpoint allows a user who is a member of a household to upload or update an image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image/
  ```
- **Request Body**: The request uses multipart/form-data for file uploads, not JSON. Include a file field with the image to upload.
  - No JSON request body is needed; instead, send a multipart/form-data request with a file.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household image was successfully uploaded or updated. |
  | 403  | Forbidden     | The user is not authorized to update this household. |
  | 404  | Not Found     | The household could not be found. |

### 4. Delete Household Image
- **Description**: This endpoint allows a user who is a member of a household to delete the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image/
  ```
- **Request Body**: No request body is needed as the household is identified through authentication.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household image was successfully deleted. |
  | 400  | Bad Request   | No image exists for the household. |
  | 403  | Forbidden     | The user is not authorized to delete this household image. |
  | 404  | Not Found     | The household could not be found. |

### 5. Delete a Household
- **Description**: This endpoint allows a user who is a member of a household to delete the entire household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body**: No request body is needed as the household ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household was successfully deleted. |
  | 403  | Forbidden     | The user is not authorized to delete this household. |
  | 404  | Not Found     | The household could not be found. |

### 6. Search Households
- **Description**: This endpoint allows an authenticated user to search for households they are a member of using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search/
  ```
- **Request Body**: The request body can include optional filters in JSON format to narrow down the search results.
  ```jsonc
  {
    "id":     123,                        // Optional: Integer, specifies a household ID to search for a single household.
    "name":   "Example Name",             // Optional: String, filters households by name (case-sensitive).
    "active": true                        // Optional: Boolean, filters households by active status.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of households matching the search criteria returned. |
  | 404  | Not Found     | No households found matching the criteria, especially if searching by ID. |

### 7. Join a Household
- **Description**: This endpoint allows an authenticated user to join an existing household by specifying the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body**: No request body is needed as the household ID is provided in the URL path and the current user is added automatically.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | User was successfully added to the household. |
  | 400  | Bad Request   | The user is already a member of the household. |
  | 404  | Not Found     | The household or user could not be found. |

### 8. Add Member to Household
- **Description**: This endpoint allows a user who is a member of a household to add another member to the same household by specifying the member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/
  ```
- **Request Body**: The request body should include the member ID in JSON format. If no member ID is provided, it defaults to adding the current user, but providing an ID is recommended for adding others.
  ```jsonc
  {
    "member_id": 456  // Optional: Integer, the ID of the member to add. If omitted, the current user may be added, but specify for others.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully added to the household. |
  | 400  | Bad Request   | The member is already in the household or the request is invalid. |
  | 403  | Forbidden     | The user is not authorized to add members to this household. |
  | 404  | Not Found     | The household or member could not be found. |

### 9. Leave Household
- **Description**: This endpoint allows a user who is a member of a household to remove themselves from it.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed as the action applies to the current user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User was successfully removed from the household. |
  | 403  | Forbidden     | The user is not authorized to leave this household or is not a member. |
  | 404  | Not Found     | The household or user could not be found. |

### 10. Remove Member from Household
- **Description**: This endpoint allows a user who is a member of a household to remove another member by specifying the member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed as the member ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully removed from the household. |
  | 400  | Bad Request   | The member is not in the household. |
  | 403  | Forbidden     | The user is not authorized to remove members from this household. |
  | 404  | Not Found     | The household or member could not be found. |

## Error Handling
Common errors when using the Households endpoints include authentication issues, invalid input, and resource not found scenarios. For example:
- **401 Unauthorized**: Occurs if the user is not logged in. Ensure authentication is set up correctly by following the Security Guide.
- **403 Forbidden**: Indicates the user lacks permission, such as not being a member of the household. Verify the user's membership and selected household.
- **404 Not Found**: Happens when a household or member ID does not exist. Double-check IDs and ensure they are valid.
- **400 Bad Request**: Results from invalid input, like duplicate names or missing required fields. Validate request data against the schema before sending.

To troubleshoot, review response details for specific error messages, ensure all required fields are provided, and confirm authentication tokens are current.

## Tips and Tricks
- When creating or updating households, choose unique and descriptive names to avoid conflicts and improve usability.
- For searching households, use filters strategically to narrow results; omitting all filters returns all households the user is a member of.
- Handle file uploads for images by using multipart/form-data requests, and ensure files are of appropriate formats (e.g., JPEG, PNG) for better compatibility.
- After joining or leaving a household, be aware that some endpoints may require re-authentication or household selection, so test authentication status post-action.
- Use optional fields in request bodies to minimize data sent, but always provide required fields to prevent errors.