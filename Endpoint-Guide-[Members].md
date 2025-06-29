## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a New Member](#1-create-a-new-member)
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
The Members endpoint provides functionality for managing user accounts and related features in the Neatly backend API. It allows users to create, update, delete, and retrieve member information, as well as handle favorites and profile pictures. This helps in maintaining user data securely and efficiently, enabling personalized experiences within the application.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a New Member
- **Description**: This endpoint is used to register a new member in the system with the provided details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: The request body must be in JSON format. All required fields must be provided, and optional fields can be included as needed.
  ```jsonc
  {
    "first_name": "John",         // Required, string, minimum length of 1 character
    "username": "john_doe",       // Required, string, minimum length of 1 character
    "password": "SecurePass123",  // Required, string
    "role": "ADULT",              // Optional, string, defaults to "ADULT" if not provided, must be a valid role
    "last_name": "Doe",           // Optional, string, minimum length of 1 character if provided
    "email": "john@example.com",  // Optional, string, must be a valid email format if provided
    "gender": "MALE",             // Optional, string, must be a valid gender value if provided
    "age": 30                     // Optional, positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created. |
  | 400  | Bad Request   | Invalid input or username/email already exists. |

### 2. Update Current Member
- **Description**: This endpoint allows the authenticated user to update their own member information, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: The request body is optional but can include any fields to update. Only provided fields are applied.
  ```jsonc
  {
    "first_name": "John",         // Optional, string, minimum length of 1 character if provided
    "last_name": "Doe",           // Optional, string, minimum length of 1 character if provided
    "username": "john_doe_new",   // Optional, string, minimum length of 1 character if provided
    "email": "new_email@example.com", // Optional, string, must be a valid email format if provided
    "role": "ADULT",              // Optional, string, must be a valid role if provided
    "password": "NewSecurePass",  // Optional, string, new password if changing
    "gender": "MALE",             // Optional, string, must be a valid gender value if provided
    "age": 31,                    // Optional, positive integer
    "active": true                // Optional, boolean, indicates if the member is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Invalid input or username/email already exists. |
  | 404  | Not Found     | Member not found. |

### 3. Update Member by ID
- **Description**: This endpoint allows updating a member's information by specifying their ID. It is restricted to the user updating their own account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, only provided fields are applied.
  ```jsonc
  {
    "first_name": "John",         // Optional, string, minimum length of 1 character if provided
    "last_name": "Doe",           // Optional, string, minimum length of 1 character if provided
    "username": "john_doe_new",   // Optional, string, minimum length of 1 character if provided
    "email": "new_email@example.com", // Optional, string, must be a valid email format if provided
    "role": "ADULT",              // Optional, string, must be a valid role if provided
    "password": "NewSecurePass",  // Optional, string, new password if changing
    "gender": "MALE",             // Optional, string, must be a valid gender value if provided
    "age": 31,                    // Optional, positive integer
    "active": true                // Optional, boolean, indicates if the member is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Invalid input or username/email already exists. |
  | 403  | Forbidden     | User is not authorized to update this member. |
  | 404  | Not Found     | Member not found. |

### 4. Delete Current Member
- **Description**: This endpoint enables the authenticated user to delete their own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed, as this endpoint operates on the authenticated user's account.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully deleted. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed, as this endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details were successfully retrieved. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: This endpoint allows searching for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search/
  ```
- **Request Body Example**: The request body is optional. If provided, it contains search filters; otherwise, all members are returned.
  ```jsonc
  {
    "id": 123,                    // Optional, positive integer, filters by member ID
    "first_name": "John",         // Optional, string, minimum length of 1 character if provided
    "last_name": "Doe",           // Optional, string, minimum length of 1 character if provided
    "username": "john_doe",       // Optional, string, minimum length of 1 character if provided
    "email": "john@example.com",  // Optional, string, must be a valid email format if provided
    "role": "ADULT",              // Optional, string, must be a valid role if provided
    "gender": "MALE",             // Optional, string, must be a valid gender value if provided
    "age": 30,                    // Optional, positive integer
    "active": true                // Optional, boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 404  | Not Found     | No members found for the specified ID. |

### 7. Add Favorite
- **Description**: This endpoint allows the authenticated user to add a favorite for an entity, such as a task or project.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites/
  ```
- **Request Body Example**: The request body must specify the type and ID of the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task",   // Required, string, e.g., "task" or "project"
    "favoritable_id": 456         // Required, integer, ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added. |
  | 400  | Bad Request   | Favorite already exists for the entity. |

### 8. Delete Favorite
- **Description**: This endpoint allows the authenticated user to remove a favorite entity by specifying its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites/
  ```
- **Request Body Example**: No request body is needed, as the endpoint uses query parameters for `favoritable_type` and `favoritable_id`.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted. |
  | 404  | Not Found     | Favorite not found for the specified entity. |

### 9. Upload Profile Picture
- **Description**: This endpoint allows the authenticated user to upload or update their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: The request body is multipart/form-data, not JSON, and must include a file. Use a field named `file` for the image.
  - Example: Send a multipart form with a file attachment (e.g., via tools like curl or Postman).
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully uploaded or updated. |
  | 400  | Bad Request   | Invalid file or no profile picture to update. |

### 10. Delete Profile Picture
- **Description**: This endpoint allows the authenticated user to delete their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed, as this endpoint operates on the authenticated user's profile picture.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully deleted. |
  | 400  | Bad Request   | No profile picture exists to delete. |

## Error Handling
Common errors when using the Members endpoints include authentication failures, invalid input, and resource not found issues. For example:
- **400 Bad Request**: This often occurs due to invalid data formats or duplicates (e.g., existing username or email). Ensure all input fields meet the specified constraints, such as minimum length or valid email format, and check for uniqueness.
- **401 Unauthorized**: Typically handled by the authentication system; verify that you are logged in and using a valid session.
- **403 Forbidden**: This means you lack permission, such as attempting to update another user's data. Confirm that you are only accessing your own resources.
- **404 Not Found**: The requested resource does not exist. Double-check IDs or search criteria for accuracy.
To troubleshoot, review API responses for detail messages, validate your requests against the provided schemas, and ensure proper authentication as described in the Security Guide.

## Tips and Tricks
- When creating or updating members, provide only the necessary fields to minimize errors and improve efficiency.
- Use the search endpoint with specific filters to retrieve targeted results, or omit filters to get all members when needed.
- For profile picture uploads, ensure the file is an image format (e.g., JPEG, PNG) and handle file size limits if applicable.
- Always handle password updates securely by using strong, unique passwords.
- Test endpoints with tools like curl or API clients to verify responses and debug issues early.