## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Delete Household](#3-delete-household)
  - [4. Search Households](#4-search-households)
  - [5. Upload Household Image](#5-upload-household-image)
  - [6. Delete Household Image](#6-delete-household-image)
  - [7. Join Household](#7-join-household)
  - [8. Leave Household](#8-leave-household)
  - [9. Remove Member from Household](#9-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint enables users to manage household groups in the Neatly application. This includes creating, updating, and deleting households, as well as handling members and images. Benefits include facilitating collaboration, organizing shared resources, and maintaining structured group interactions.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household
- **Description**: This endpoint allows you to create a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body**: The request body should be in JSON format. Here is an example:
  ```jsonc
  {
    "name": "Family Home"  // Required string, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | Household was successfully created. |
  | 400  | Bad Request | The household name already exists or is invalid. |

### 2. Update Household
- **Description**: This endpoint allows you to update an existing household's name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body**: The request body should be in JSON format. Here is an example:
  ```jsonc
  {
    "name":   "Updated Name",  // Optional string, must be unique and at least 1 character long if provided
    "active": true             // Optional boolean, indicates whether the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Household was successfully updated. |
  | 400  | Bad Request | The new household name is already taken or invalid. |
  | 403  | Forbidden  | The user is not authorized to update this household. |
  | 404  | Not Found  | The household was not found. |

### 3. Delete Household
- **Description**: This endpoint allows you to delete an existing household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household was successfully deleted. |
  | 403  | Forbidden     | The user is not authorized to delete this household. |
  | 404  | Not Found     | The household was not found. |

### 4. Search Households
- **Description**: This endpoint allows you to search for households that the authenticated user is a member of, using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body**: The request body should be in JSON format. Here is an example:
  ```jsonc
  {
    "id":     123,             // Optional positive integer, specifies a household ID to search for
    "name":   "Home Search",   // Optional string, filters by household name
    "active": true             // Optional boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Returns a list of households matching the search criteria. |
  | 404  | Not Found | The specified household ID was not found (if ID is provided). |

### 5. Upload Household Image
- **Description**: This endpoint allows you to upload or update an image for a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body**: This endpoint uses multipart/form-data for file uploads. Provide a file field named "file" containing the image. No JSON body is required.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Image was successfully uploaded or updated. |
  | 403  | Forbidden  | The user is not authorized to update this household. |
  | 404  | Not Found  | The household was not found. |

### 6. Delete Household Image
- **Description**: This endpoint allows you to delete the image associated with a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as the household is identified through authentication.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 200  | OK        | Image was successfully deleted. |
  | 400  | Bad Request | No image exists for the household. |
  | 403  | Forbidden  | The user is not authorized to delete the image. |
  | 404  | Not Found  | The household was not found. |

### 7. Join Household
- **Description**: This endpoint allows the authenticated user to join a household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the current user.
- **HTTP Responses**:
  | Code | Name      | Description |
  |------|-----------|-------------|
  | 201  | Created   | The user was successfully added to the household. |
  | 400  | Bad Request | The user is already a member of the household. |
  | 404  | Not Found  | The household was not found. |

### 8. Leave Household
- **Description**: This endpoint allows the authenticated user to remove themselves from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the current user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The user was successfully removed from the household. |
  | 403  | Forbidden     | The user is not authorized to leave or is not a member. |
  | 404  | Not Found     | The household or user was not found. |

### 9. Remove Member from Household
- **Description**: This endpoint allows a household member to remove another member by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | The member was successfully removed from the household. |
  | 400  | Bad Request   | The member is not part of the household. |
  | 403  | Forbidden     | The user is not authorized to remove members. |
  | 404  | Not Found     | The household or member was not found. |

## Error Handling
Common errors when using the Households endpoints include:
- 400 Bad Request: Occurs due to invalid input, such as duplicate names or missing fields. Check that all required data is provided and meets the specified constraints.
- 401 Unauthorized: Indicates the user is not authenticated. Ensure you are logged in and refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication steps.
- 403 Forbidden: Happens when the user lacks permission, such as not being a household member. Verify your membership and authorization for the action.
- 404 Not Found: Results from referencing non-existent resources, like an invalid household or member ID. Confirm the IDs or paths in your request.
- Other errors: For unexpected issues, review the request format, HTTP method, and path. Always check response details for specific error messages.

## Tips and Tricks
- Choose unique and descriptive names when creating households to avoid conflicts and improve searchability.
- Use the search endpoint with filters to efficiently retrieve specific households without unnecessary data.
- For image-related endpoints, ensure files are in supported formats (e.g., JPEG or PNG) to prevent upload errors.
- After actions like joining or leaving a household, refresh your session or token to reflect changes in authentication context.
- Handle all responses by checking status codes and incorporating error handling in your application for a better user experience.