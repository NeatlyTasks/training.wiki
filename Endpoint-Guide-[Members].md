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

The Members endpoint in the Neatly backend API handles user account management, including creation, updates, deletion, searching, favorites management, and profile picture handling. This allows users to register, personalize their profiles, and interact with the application effectively. Most endpoints require authentication; for details, refer to the Authentication Guide.

## Endpoints

This section details the available endpoints for managing members. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Member

- **Description**: Create a new member account, typically used for user registration. This endpoint checks for duplicates and validates input before creating the account.
- **Authentication**: No authentication required.
- **HTTP method and path**:
  ```http
  POST /members
  ```
- **Request body example**: The request body should be in JSON format based on the MemberCreate schema. All required fields must be provided, and optional fields can be included as needed.
  ```jsonc
  {
    "first_name": "John",          // Required, string with minimum length of 1
    "username": "johndoe",         // Required, string with minimum length of 1
    "password": "SecurePass123",   // Required, string; must meet password complexity rules
    "role": "ADULT",               // Optional, defaults to "ADULT"; must be one of: "ADULT", "CHILD", "GUEST"
    "last_name": "Doe",            // Optional, string with minimum length of 1
    "email": "john@example.com",   // Optional, valid email address
    "gender": "MALE",              // Optional, must be one of: "MALE", "FEMALE", "OTHER", "PREFER_NOT_TO_SAY"
    "age": 30                      // Optional, positive integer
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email, or validation failure |

### 2. Update Current Member

- **Description**: Update the details of the currently authenticated member, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  PUT /members/me
  ```
- **Request body example**: The request body should be in JSON format based on the MemberUpdate schema. All fields are optional, and only provided fields are updated.
  ```jsonc
  {
    "first_name": "John",          // Optional, string with minimum length of 1
    "last_name": "Doe",            // Optional, string with minimum length of 1
    "username": "johndoe_updated", // Optional, string with minimum length of 1; must be unique
    "email": "john.updated@example.com", // Optional, valid email address; must be unique
    "role": "ADULT",               // Optional, must be one of: "ADULT", "CHILD", "GUEST"
    "password": "NewSecurePass456",// Optional, string; must meet password complexity rules if provided
    "gender": "MALE",              // Optional, must be one of: "MALE", "FEMALE", "OTHER", "PREFER_NOT_TO_SAY"
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean indicating account status
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email |
  | 404  | Not Found     | Member not found |

### 3. Update Member by ID

- **Description**: Update a member's details by specifying their ID. This endpoint ensures that only the authenticated user can update their own information.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request body example**: The request body should be in JSON format based on the MemberUpdate schema. All fields are optional, and only provided fields are updated. The {member_id} is part of the URL path.
  ```jsonc
  {
    "first_name": "John",          // Optional, string with minimum length of 1
    "last_name": "Doe",            // Optional, string with minimum length of 1
    "username": "johndoe_updated", // Optional, string with minimum length of 1; must be unique
    "email": "john.updated@example.com", // Optional, valid email address; must be unique
    "role": "ADULT",               // Optional, must be one of: "ADULT", "CHILD", "GUEST"
    "password": "NewSecurePass456",// Optional, string; must meet password complexity rules if provided
    "gender": "MALE",              // Optional, must be one of: "MALE", "FEMALE", "OTHER", "PREFER_NOT_TO_SAY"
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean indicating account status
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated |
  | 400  | Bad Request   | Invalid input, such as duplicate username or email |
  | 403  | Forbidden     | Not authorized to update this member |
  | 404  | Not Found     | Member not found |

### 4. Delete Current Member

- **Description**: Delete the account of the currently authenticated member. This action is permanent and removes the member from the system.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/me
  ```
- **Request body example**: No request body is needed for this endpoint.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully deleted |
  | 404  | Not Found     | Member not found |

### 5. Get Current Member

- **Description**: Retrieve the details of the currently authenticated member, including profile information.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  GET /members/me
  ```
- **Request body example**: No request body is needed for this endpoint.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details were successfully retrieved |
  | 404  | Not Found     | Member not found |

### 6. Search Members

- **Description**: Search for members based on provided filters or return all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/search
  ```
- **Request body example**: The request body should be in JSON format based on the MemberSearch schema. All fields are optional, allowing flexible filtering.
  ```jsonc
  {
    "id": 123,                     // Optional, positive integer; if provided, returns a single member or 404 if not found
    "first_name": "John",          // Optional, string with minimum length of 1
    "last_name": "Doe",            // Optional, string with minimum length of 1
    "username": "johndoe",         // Optional, string with minimum length of 1
    "email": "john@example.com",   // Optional, valid email address
    "role": "ADULT",               // Optional, must be one of: "ADULT", "CHILD", "GUEST"
    "gender": "MALE",              // Optional, must be one of: "MALE", "FEMALE", "OTHER", "PREFER_NOT_TO_SAY"
    "age": 30,                     // Optional, positive integer
    "active": true                 // Optional, boolean indicating account status
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned |
  | 404  | Not Found     | Member not found when searching by ID |

### 7. Add Favorite

- **Description**: Add a favorite entity (e.g., a task or project) for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/favorites
  ```
- **Request body example**: The request body should be in JSON format based on the FavoriteCreate schema. Both fields are required.
  ```jsonc
  {
    "favoritable_type": "task",    // Required, string; e.g., "task", "project"
    "favoritable_id": 456          // Required, integer; ID of the entity to favorite
  }
  ```
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added |
  | 400  | Bad Request   | Favorite already exists or invalid input |

### 8. Delete Favorite

- **Description**: Remove a favorite entity for the current user based on its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/favorites
  ```
- **Request body example**: No request body is needed. Parameters are provided in the query string.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted |
  | 404  | Not Found     | Favorite not found |

### 9. Upload Profile Picture

- **Description**: Upload or update the profile picture for the current member. The image is handled as a file upload.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request body example**: No JSON request body is used. Instead, send a multipart/form-data request with a field named "file" containing the image file.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully uploaded or updated |
  | 400  | Bad Request   | Invalid file or no file provided |

### 10. Delete Profile Picture

- **Description**: Delete the profile picture of the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request body example**: No request body is needed for this endpoint.
- **HTTP responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully deleted |
  | 400  | Bad Request   | No profile picture exists to delete |

## Error Handling

When using the Members endpoints, common errors may occur due to invalid input, authentication issues, or resource conflicts. Here are some typical HTTP error codes and troubleshooting steps:

- **400 Bad Request**: Indicates invalid input data, such as missing required fields, invalid formats, or duplicates. Troubleshooting: Validate all input against the schema before sending the request. Check the response body for specific error details.
- **401 Unauthorized**: Occurs when authentication fails, often due to an invalid or missing authentication token. Troubleshooting: Ensure the authentication token is correctly included in the request headers and is still valid.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update another user's data. Troubleshooting: Verify that the request is made with the correct user context and that the user has the necessary access.
- **404 Not Found**: Returned when a specified resource, like a member ID, does not exist. Troubleshooting: Confirm the ID or other identifiers are correct and exist in the system.
- **409 Conflict**: May occur for operations like adding a duplicate favorite. Troubleshooting: Check for existing records before performing the action.

Always review the response body for detailed error messages, which provide additional context for resolution.

## Tips and Tricks

To make effective use of the Members endpoints, consider the following best practices:

- Use the `/me` endpoints for managing the current user's data, as they simplify authentication and reduce the need for specifying IDs.
- When creating or updating members, ensure passwords meet complexity requirements to enhance security.
- For search operations, provide specific filters to limit results and improve efficiency, especially in large datasets.
- Handle file uploads for profile pictures using multipart/form-data to avoid JSON formatting issues.
- Test endpoints with optional fields omitted to understand default behaviors, such as role defaults in member creation.
- Implement retry logic for transient errors, but always handle authentication-related errors by re-authenticating the user.