- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Member](#1-create-member)
  - [2. Update Current Member](#2-update-current-member)
  - [3. Update Member by ID](#3-update-member-by-id)
  - [4. Delete Current Member](#4-delete-current-member)
  - [5. Get Current Member](#5-get-current-member)
  - [6. Search Members](#6-search-members)
  - [7. Add Favorite](#7-add-favorite)
  - [8. Delete Favorite](#8-delete-favorite)
  - [9. Upload Profile Picture](#9-upload-profile-picture)
  - [10. Delete Profile Picture](#10-delete-profile-picture)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Members endpoint in the Neatly backend API allows users to manage their personal profiles, including creating accounts, updating details, handling favorites, and managing profile pictures. This functionality supports user personalization and engagement within the application, enabling features like profile customization and quick access to preferred items.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with member data. Each endpoint requires the user to be logged in to access. Endpoints are listed in a logical order for ease of reference.

### 1. Create Member

- **Description**: This endpoint is used to register a new member account with the required details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body**: A JSON object is required to provide member details. The following example includes all possible attributes based on the schema:
  ```jsonc
  {
    "first_name": "John",       // Required, string with minimum length of 1
    "username": "john_doe",     // Required, string with minimum length of 1
    "password": "securepass",   // Required, string
    "role": "ADULT",            // Optional, string (defaults to "ADULT" if not provided)
    "last_name": "Doe",         // Optional, string with minimum length of 1
    "email": "john@example.com",// Optional, valid email string
    "gender": "MALE",           // Optional, string representing gender
    "age": 30                   // Optional, positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created. |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email. |

### 2. Update Current Member

- **Description**: This endpoint allows the authenticated user to update their own member profile with new information.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body**: A JSON object is required, but all fields are optional. Only provided fields will be updated. Example with all attributes:
  ```jsonc
  {
    "first_name": "John",       // Optional, string with minimum length of 1
    "last_name": "Doe",         // Optional, string with minimum length of 1
    "username": "john_doe",     // Optional, string with minimum length of 1
    "email": "john@example.com",// Optional, valid email string
    "role": "ADULT",            // Optional, string
    "password": "newpass",      // Optional, string (new password to set)
    "gender": "MALE",           // Optional, string representing gender
    "age": 30,                  // Optional, positive integer
    "active": true              // Optional, boolean indicating account status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email. |
  | 404  | Not Found     | Member does not exist. |

### 3. Update Member by ID

- **Description**: This endpoint allows updating a member's profile by specifying their ID. It ensures that only the authenticated user can update their own details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body**: A JSON object is required, but all fields are optional. Only provided fields will be updated. Example with all attributes:
  ```jsonc
  {
    "first_name": "John",       // Optional, string with minimum length of 1
    "last_name": "Doe",         // Optional, string with minimum length of 1
    "username": "john_doe",     // Optional, string with minimum length of 1
    "email": "john@example.com",// Optional, valid email string
    "role": "ADULT",            // Optional, string
    "password": "newpass",      // Optional, string (new password to set)
    "gender": "MALE",           // Optional, string representing gender
    "age": 30,                  // Optional, positive integer
    "active": true              // Optional, boolean indicating account status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email. |
  | 403  | Forbidden     | User is not authorized to update this member. |
  | 404  | Not Found     | Member with the specified ID does not exist. |

### 4. Delete Current Member

- **Description**: This endpoint enables the authenticated user to permanently delete their own account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the authenticated user's account.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully deleted. |
  | 404  | Not Found     | Member does not exist. |

### 5. Get Current Member

- **Description**: This endpoint retrieves the details of the authenticated user's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed, as the endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details were successfully retrieved. |
  | 404  | Not Found     | Member does not exist. |

### 6. Search Members

- **Description**: This endpoint allows searching for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body**: A JSON object is required for search criteria, but all fields are optional. If no fields are provided, all members are returned. Example with all attributes:
  ```jsonc
  {
    "id": 1,                    // Optional, positive integer for member ID
    "first_name": "John",       // Optional, string with minimum length of 1
    "last_name": "Doe",         // Optional, string with minimum length of 1
    "username": "john_doe",     // Optional, string with minimum length of 1
    "email": "john@example.com",// Optional, valid email string
    "role": "ADULT",            // Optional, string
    "gender": "MALE",           // Optional, string representing gender
    "age": 30,                  // Optional, positive integer
    "active": true              // Optional, boolean indicating account status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Members matching the search criteria were successfully retrieved. |
  | 404  | Not Found     | No members found for the specified ID (if provided). |

### 7. Add Favorite

- **Description**: This endpoint allows the authenticated user to add a favorite item, such as a task or project, associated with their account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body**: A JSON object is required to specify the item to favorite. Example:
  ```jsonc
  {
    "favoritable_type": "task", // Required, string (e.g., "task", "project")
    "favoritable_id": 123       // Required, integer ID of the item
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added. |
  | 400  | Bad Request   | Favorite already exists for this item. |

### 8. Delete Favorite

- **Description**: This endpoint allows the authenticated user to remove a favorite item by specifying its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed. Instead, use query parameters to specify the favorite details. For example, append `?favoritable_type=task&favoritable_id=123` to the URL.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted. |
  | 404  | Not Found     | Favorite does not exist. |

### 9. Upload Profile Picture

- **Description**: This endpoint allows the authenticated user to upload or update their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body**: Expects multipart/form-data, not JSON. Include a field named "file" with the image file to upload.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully uploaded or updated. |
  | 400  | Bad Request   | No file provided or invalid file. |

### 10. Delete Profile Picture

- **Description**: This endpoint allows the authenticated user to remove their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the authenticated user's profile.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully deleted. |
  | 400  | Bad Request   | No profile picture exists to delete. |

## Error Handling

When using the Members endpoint, common errors may occur due to authentication issues, invalid input, or resource not found. For authentication-related errors (e.g., 401 Unauthorized), ensure the user is logged in and refer to the [Security Guide](Endpoint-Guide-[Security]) for proper authentication setup. Validation errors (e.g., 400 Bad Request) often result from missing required fields, invalid data types, or duplicates; always validate input data against the schema before sending requests. If a 404 Not Found error occurs, confirm that the member ID or favorite details are correct. For troubleshooting, check API response details for specific error messages and review request parameters.

## Tips and Tricks

- Use the correct HTTP methods (e.g., POST for creating, PUT for updating) to avoid method not allowed errors.
- For optional fields in request bodies, only include those that need to be set or updated to keep requests concise.
- When searching members, start with minimal filters to retrieve broader results, then refine as needed.
- Handle file uploads for profile pictures using multipart/form-data to ensure compatibility.
- Always test endpoints in a development environment first to understand response behaviors and avoid unintended changes in production.
- Monitor response codes closely; successful operations often return 200, 201, or 204, while errors provide codes like 400 or 404 for quick debugging.