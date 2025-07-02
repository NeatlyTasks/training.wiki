## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Join Household](#7-join-household)
  - [8. Leave Household](#8-leave-household)
  - [9. Remove Member from Household](#9-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household entities within the Neatly backend API. This includes creating, updating, and deleting households, as well as handling membership and related actions. Households help organize users into groups for shared activities, improving collaboration and data management.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household
- **Description**: This endpoint enables a user to create a new household with a unique name. The user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body**: A JSON object is required to provide the household details.
  ```jsonc
  {
    "name": "Family Home" // Required: The name of the household, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household was successfully created. |
  | 400  | Bad Request   | Household name already exists or invalid input. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |

### 2. Update Household
- **Description**: This endpoint allows a household member to update the household's name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body**: A JSON object is required, but fields are optional, allowing partial updates.
  ```jsonc
  {
    "name":   "Updated Name", // Optional: The new name of the household, must be unique and at least 1 character long if provided
    "active": true            // Optional: Whether the household is active, a boolean value
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household was successfully updated. |
  | 400  | Bad Request   | New household name already exists or invalid input. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 3. Upload Household Image
- **Description**: This endpoint allows a household member to upload or update an image for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body**: Expects multipart/form-data, not JSON, with a file field for the image.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image was successfully uploaded or updated. |
  | 400  | Bad Request   | Invalid file or input error. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 4. Delete Household Image
- **Description**: This endpoint allows a household member to delete the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the currently selected household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image was successfully deleted. |
  | 400  | Bad Request   | No image exists to delete. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to delete this household image. |
  | 404  | Not Found     | Household not found. |

### 5. Delete Household
- **Description**: This endpoint allows a household member to delete the entire household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household was successfully deleted. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to delete this household. |
  | 404  | Not Found     | Household not found. |

### 6. Search Households
- **Description**: This endpoint allows a user to search for households they are a member of using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body**: A JSON object is required, but all fields are optional.
  ```jsonc
  {
    "id":     123,          // Optional: The ID of the household to search for, a positive integer
    "name":   "Home",       // Optional: The name of the household to search for, at least 1 character long
    "active": true          // Optional: Whether to filter by active status, a boolean value
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of households matching the search criteria. |
  | 400  | Bad Request   | Invalid input in the search parameters. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 404  | Not Found     | No households found matching the criteria, especially if searching by ID. |

### 7. Join Household
- **Description**: This endpoint allows a user to join a specified household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body**: No request body is needed, as the endpoint adds the current user to the household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | User was successfully added to the household. |
  | 400  | Bad Request   | User is already a member of the household. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 404  | Not Found     | Household or user not found. |

### 8. Leave Household
- **Description**: This endpoint allows a user to remove themselves from the currently selected household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the current user and selected household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User was successfully removed from the household. |
  | 400  | Bad Request   | User is not a member of the household. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to leave this household. |
  | 404  | Not Found     | Household or user not found. |

### 9. Remove Member from Household
- **Description**: This endpoint allows a household member to remove another member from the household by specifying the member's ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully removed from the household. |
  | 400  | Bad Request   | Member is not part of the household. |
  | 401  | Unauthorized  | Authentication failed or user not logged in. |
  | 403  | Forbidden     | User is not authorized to remove members from this household. |
  | 404  | Not Found     | Household or member not found. |

## Error Handling
- Common errors include authentication failures (e.g., 401 Unauthorized), which often indicate that the user is not logged in or the session has expired. Ensure proper login and session management.
- Authorization errors (e.g., 403 Forbidden) may occur if the user lacks permission, such as not being a member of the household. Verify user membership before performing actions.
- Not Found errors (e.g., 404) can result from invalid IDs or non-existent resources. Double-check IDs and ensure they are correctly provided in the request.
- Bad Request errors (e.g., 400) are typically due to invalid input, such as duplicate names or missing required fields. Validate data against the schema before sending requests.
- For troubleshooting, check API response details for specific error messages, and refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication issues.

## Tips and Tricks
- When creating or updating households, choose unique names to avoid conflicts and ensure smooth operation.
- Use the search endpoint to efficiently filter households based on specific criteria, reducing the need for multiple requests.
- For image uploads, ensure the file is in a supported format and size to prevent errors; test with small files first.
- Handle household selection carefully, as some endpoints require it; make sure the user's context is set correctly after login or household changes.
- When removing members, confirm the action to avoid accidental data loss, and consider using the leave endpoint for self-removal to simplify user experience.
- Monitor response status codes to handle errors gracefully in your application, improving reliability and user feedback.