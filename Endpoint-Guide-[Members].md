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
The Members endpoint allows users to manage their personal accounts and related features in the Neatly backend API. This includes creating new accounts, updating profile information, managing favorites, and handling profile pictures. By using these endpoints, users can maintain accurate and secure user data, which enhances personalization and user experience within the application.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a New Member
- **Description**: This endpoint is used to register a new member account with the required details. It ensures uniqueness of username and email.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members
  ```
- **Request body example**: A JSON object is required. The example below includes all possible attributes with comments indicating if they are required or optional, along with constraints.
  ```jsonc
  {
    "first_name": "John",         // Required, string, minimum length of 1 character
    "username": "john_doe",       // Required, string, minimum length of 1 character, must be unique
    "password": "SecurePass123",  // Required, string, must meet password policy (e.g., complexity requirements)
    "role": "ADULT",              // Optional, string, enum value (e.g., "ADULT", "CHILD"), defaults to "ADULT"
    "last_name": "Doe",           // Optional, string, minimum length of 1 character
    "email": "john@example.com",  // Optional, valid email address
    "gender": "MALE",             // Optional, string, enum value (e.g., "MALE", "FEMALE", "OTHER")
    "age": 30                     // Optional, positive integer
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully |
  | 400  | Bad Request   | Username or email already exists |

### 2. Update Current Member
- **Description**: This endpoint allows a user to update their own account information, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  PUT /members/me
  ```
- **Request body example**: A JSON object is required. Only the fields to be updated need to be included. The example shows all possible attributes with comments.
  ```jsonc
  {
    "first_name": "John",         // Optional, string, minimum length of 1 character
    "last_name": "Doe",           // Optional, string, minimum length of 1 character
    "username": "john_doe",       // Optional, string, minimum length of 1 character, must be unique
    "email": "john@example.com",  // Optional, valid email address, must be unique
    "role": "ADULT",              // Optional, string, enum value (e.g., "ADULT", "CHILD")
    "password": "NewSecurePass",  // Optional, string, must meet password policy if provided
    "gender": "MALE",             // Optional, string, enum value (e.g., "MALE", "FEMALE", "OTHER")
    "age": 30,                    // Optional, positive integer
    "active": true                // Optional, boolean, indicates if the account is active
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully |
  | 400  | Bad Request   | Username or email already exists, or invalid input |
  | 404  | Not Found     | Member not found |

### 3. Update Member by ID
- **Description**: This endpoint allows a user to update their own account information by specifying the member ID. It is similar to updating via /me but uses an ID path parameter.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request body example**: A JSON object is required. Only the fields to be updated need to be included. The example shows all possible attributes with comments.
  ```jsonc
  {
    "first_name": "John",         // Optional, string, minimum length of 1 character
    "last_name": "Doe",           // Optional, string, minimum length of 1 character
    "username": "john_doe",       // Optional, string, minimum length of 1 character, must be unique
    "email": "john@example.com",  // Optional, valid email address, must be unique
    "role": "ADULT",              // Optional, string, enum value (e.g., "ADULT", "CHILD")
    "password": "NewSecurePass",  // Optional, string, must meet password policy if provided
    "gender": "MALE",             // Optional, string, enum value (e.g., "MALE", "FEMALE", "OTHER")
    "age": 30,                    // Optional, positive integer
    "active": true                // Optional, boolean, indicates if the account is active
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully |
  | 400  | Bad Request   | Username or email already exists, or invalid input |
  | 403  | Forbidden     | Not authorized to update this member |
  | 404  | Not Found     | Member not found |

### 4. Delete Current Member
- **Description**: This endpoint enables a user to delete their own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/me
  ```
- **Request body example**: No request body is needed.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member deleted successfully |
  | 404  | Not Found     | Member not found |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the currently authenticated user's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  GET /members/me
  ```
- **Request body example**: No request body is needed.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details retrieved successfully |
  | 404  | Not Found     | Member not found |

### 6. Search Members
- **Description**: This endpoint allows searching for members based on various filters or returns all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/search
  ```
- **Request body example**: A JSON object is optional. If provided, it contains search filters. The example shows all possible attributes with comments.
  ```jsonc
  {
    "id": 1,                      // Optional, positive integer, searches by member ID
    "first_name": "John",         // Optional, string, minimum length of 1 character
    "last_name": "Doe",           // Optional, string, minimum length of 1 character
    "username": "john_doe",       // Optional, string, minimum length of 1 character
    "email": "john@example.com",  // Optional, valid email address
    "role": "ADULT",              // Optional, string, enum value (e.g., "ADULT", "CHILD")
    "gender": "MALE",             // Optional, string, enum value (e.g., "MALE", "FEMALE", "OTHER")
    "age": 30,                    // Optional, positive integer
    "active": true                // Optional, boolean, filters by active status
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned |
  | 404  | Not Found     | Member not found when searching by ID |

### 7. Add Favorite
- **Description**: This endpoint allows a user to add a favorite entity, such as a task or project, associated with their account.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/favorites
  ```
- **Request body example**: A JSON object is required. The example includes all attributes with comments.
  ```jsonc
  {
    "favoritable_type": "task",   // Required, string, e.g., "task", "project"
    "favoritable_id": 123         // Required, integer, ID of the entity to favorite
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully |
  | 400  | Bad Request   | Favorite already exists |

### 8. Delete Favorite
- **Description**: This endpoint allows a user to remove a favorite entity by specifying its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/favorites
  ```
- **Request body example**: No request body is needed. Instead, use query parameters: `favoritable_type` (string, e.g., "task") and `favoritable_id` (integer).
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully |
  | 404  | Not Found     | Favorite not found |

### 9. Upload Profile Picture
- **Description**: This endpoint allows a user to upload or update their profile picture. The request should include a file upload.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request body example**: This endpoint uses multipart/form-data for file uploads. The example shows the required field.
  ```jsonc
  {
    "file": "profile.jpg"         // Required, file upload, image file (e.g., JPEG, PNG)
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded successfully |
  | 400  | Bad Request   | Invalid file or no file provided |

### 10. Delete Profile Picture
- **Description**: This endpoint allows a user to delete their existing profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request body example**: No request body is needed.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted successfully |
  | 400  | Bad Request   | No profile picture to delete |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid, such as duplicate usernames or emails, or when required fields are missing. Troubleshooting: Verify that all required fields are provided and that values meet the specified constraints (e.g., unique usernames).
- **403 Forbidden**: Happens when a user attempts to access or modify data they are not authorized for, such as updating another member's details. Troubleshooting: Ensure the request is made with the correct user credentials and that the user is only accessing their own data.
- **404 Not Found**: Returned when a requested resource, like a member or favorite, does not exist. Troubleshooting: Check that the ID or other identifiers are correct and that the resource has not been deleted.
- **Authentication Errors**: If authentication fails, refer to the [Security Guide](Endpoint-Guide-[Security]) for details. Common issues include expired sessions or invalid credentials; ensure the user is logged in before making requests.

## Tips and Tricks
- Always provide strong, unique passwords when creating or updating accounts to enhance security.
- When searching for members, use specific filters to narrow results and improve efficiency, rather than retrieving all members.
- For profile picture uploads, use standard image formats (e.g., JPEG, PNG) and ensure file sizes are reasonable to avoid upload errors.
- Handle potential errors gracefully in your application by checking response codes and providing user-friendly messages.
- Test endpoints with optional fields to understand default behaviors, such as how unset fields are handled during updates.