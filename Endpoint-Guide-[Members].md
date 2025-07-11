## Table of Contents
- [Recent Changes](#recent-changes)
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
  - [11. Create Managed Member](#11-create-managed-member)
  - [12. Get Managed Members for Current User](#12-get-managed-members-for-current-user)
  - [13. Get Managed Members by Member ID](#13-get-managed-members-by-member-id)
  - [14. Get Managers for Current User](#14-get-managers-for-current-user)
  - [15. Get Managers by Member ID](#15-get-managers-by-member-id)
  - [16. Add Manager to Member](#16-add-manager-to-member)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
No recent changes to the `Members` API in the last 3 commits.

## Overview
The Members API enables users to manage their personal profiles, favorites, and relationships with other members in the Neatly application. It supports creating, updating, and retrieving member information, as well as handling features like profile pictures and managed member accounts, which help in organizing family or group dynamics. This API is essential for user personalization and interaction within the app.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Member
- **Description**: This endpoint is used to register a new member account with the required details.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",            // Required: The member's first name (minimum length: 1 character)
    "username": "john_doe",          // Required: The member's username (minimum length: 3 characters, alphanumeric and underscores only)
    "password": "SecurePass123!",    // Required: The member's password (minimum length: 8 characters)
    "last_name": "Doe",              // Optional: The member's last name (minimum length: 1 character if provided)
    "email": "john@example.com",     // Optional: The member's email address (must be a valid email format if provided)
    "gender": "male",                // Optional: The member's gender (e.g., "male", "female", "other" if supported)
    "age": 30,                       // Optional: The member's age (integer between 0 and 120 inclusive if provided)
    "pin": "1234"                    // Optional: A PIN for additional security (string if provided)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Successfully created a new member. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: This endpoint allows a user to update their own member information, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",            // Optional: The member's first name (minimum length: 1 character if provided)
    "last_name": "Doe",              // Optional: The member's last name (minimum length: 1 character if provided)
    "username": "john_doe_updated",  // Optional: The member's username (minimum length: 3 characters, alphanumeric and underscores only if provided)
    "email": "john.updated@example.com", // Optional: The member's email address (must be a valid email format if provided)
    "password": "NewSecurePass!",    // Optional: The member's new password (minimum length: 8 characters if provided)
    "gender": "male",                // Optional: The member's gender (e.g., "male", "female", "other" if supported)
    "age": 31,                       // Optional: The member's age (integer between 0 and 120 inclusive if provided)
    "active": true,                  // Optional: Whether the member account is active (boolean if provided)
    "pin": "5678"                    // Optional: A PIN for additional security (string if provided)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully updated the member. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 404  | Not Found         | Member not found. |

### 3. Update Member by ID
- **Description**: This endpoint allows a user to update a specific member's information by ID, with authorization checks to ensure only the member or their managers can make changes.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",            // Optional: The member's first name (minimum length: 1 character if provided)
    "last_name": "Doe",              // Optional: The member's last name (minimum length: 1 character if provided)
    "username": "john_doe_updated",  // Optional: The member's username (minimum length: 3 characters, alphanumeric and underscores only if provided)
    "email": "john.updated@example.com", // Optional: The member's email address (must be a valid email format if provided)
    "password": "NewSecurePass!",    // Optional: The member's new password (minimum length: 8 characters if provided)
    "gender": "male",                // Optional: The member's gender (e.g., "male", "female", "other" if supported)
    "age": 31,                       // Optional: The member's age (integer between 0 and 120 inclusive if provided)
    "active": true,                  // Optional: Whether the member account is active (boolean if provided)
    "pin": "5678"                    // Optional: A PIN for additional security (string if provided)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully updated the member. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 403  | Forbidden         | Not authorized to update this member. |
  | 404  | Not Found         | Member not found. |

### 4. Delete Current Member
- **Description**: This endpoint allows a user to delete their own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Successfully deleted the member. |
  | 404  | Not Found         | Member not found. |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the currently logged-in user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully retrieved member details. |
  | 404  | Not Found         | Member not found. |

### 6. Search Members
- **Description**: This endpoint searches for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id": 123,                       // Optional: The member's ID (positive integer if provided)
    "first_name": "John",            // Optional: The member's first name (minimum length: 1 character if provided)
    "last_name": "Doe",              // Optional: The member's last name (minimum length: 1 character if provided)
    "username": "john_doe",          // Optional: The member's username (minimum length: 3 characters, alphanumeric and underscores only if provided)
    "email": "john@example.com",     // Optional: The member's email address (must be a valid email format if provided)
    "role": "adult",                 // Optional: The member's role (e.g., "adult", "child" if supported)
    "gender": "male",                // Optional: The member's gender (e.g., "male", "female", "other" if supported)
    "age": 30,                       // Optional: The member's age (integer between 0 and 120 inclusive if provided)
    "active": true                   // Optional: Whether the member account is active (boolean if provided)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully returned a list of matching members. |
  | 404  | Not Found         | Member not found when searching by ID. |

### 7. Add Favorite
- **Description**: This endpoint allows a user to mark an entity, such as a task or project, as a favorite.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**:
  ```jsonc
  {
    "favoritable_type": "task",      // Required: The type of entity being favorited (e.g., "task", "project")
    "favoritable_id": 456            // Required: The ID of the entity being favorited (integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Successfully added the favorite. |
  | 400  | Bad Request       | Favorite already exists. |

### 8. Delete Favorite
- **Description**: This endpoint allows a user to remove a favorite entity by its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed; use query parameters for `favoritable_type` and `favoritable_id`.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Successfully deleted the favorite. |
  | 404  | Not Found         | Favorite not found. |

### 9. Upload Profile Picture
- **Description**: This endpoint allows a user to upload or update their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: This endpoint uses multipart/form-data. Provide a file in the `file` field.
  ```jsonc
  {
    "file": "profile.jpg"            // Required: The profile picture file (e.g., JPEG, PNG)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully uploaded the profile picture. |
  | 400  | Bad Request       | Invalid file or upload error. |

### 10. Delete Profile Picture
- **Description**: This endpoint allows a user to remove their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully deleted the profile picture. |
  | 400  | Bad Request       | No profile picture to delete. |

### 11. Create Managed Member
- **Description**: This endpoint allows an authorized user (e.g., an adult) to create a managed member account, such as for a child, without a username or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "ChildName",       // Required: The managed member's first name (minimum length: 1 character)
    "last_name": "FamilyName",       // Optional: The managed member's last name (minimum length: 1 character if provided)
    "gender": "male",                // Optional: The managed member's gender (e.g., "male", "female", "other" if supported)
    "age": 10                        // Optional: The managed member's age (integer between 0 and 120 inclusive if provided)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Successfully created the managed member. |
  | 400  | Bad Request       | Invalid input or email already exists. |
  | 403  | Forbidden         | Not authorized to create managed members. |

### 12. Get Managed Members for Current User
- **Description**: This endpoint retrieves a list of managed members for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully returned the list of managed members. |

### 13. Get Managed Members by Member ID
- **Description**: This endpoint retrieves a list of managed members for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully returned the list of managed members. |
  | 403  | Forbidden         | Not authorized to view this member's managed members. |
  | 404  | Not Found         | Member not found. |

### 14. Get Managers for Current User
- **Description**: This endpoint retrieves a list of managers for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully returned the list of managers. |

### 15. Get Managers by Member ID
- **Description**: This endpoint retrieves a list of managers for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Successfully returned the list of managers. |
  | 403  | Forbidden         | Not authorized to view this member's managers. |
  | 404  | Not Found         | Member not found. |

### 16. Add Manager to Member
- **Description**: This endpoint assigns a new manager to a managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Successfully added the manager. |
  | 400  | Bad Request       | Manager already assigned. |
  | 403  | Forbidden         | Not authorized to manage this member. |
  | 404  | Not Found         | Member or manager not found. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid or conflicts exist, such as duplicate usernames or emails. Check the request body for required fields and constraints, and ensure all provided values meet the specified formats (e.g., email validation).
- **403 Forbidden**: Happens when a user lacks permission, such as attempting to update or view another member's data without authorization. Verify that the user is logged in and has the appropriate role or relationship (e.g., manager status).
- **404 Not Found**: Returned when a member or favorite is not found. Confirm that the member ID or other identifiers are correct and exist in the system.
- **General Troubleshooting**: Always include authentication headers if required. For endpoints involving file uploads, ensure the file is in a supported format and size. If errors persist, review the response details for specific messages and retry with corrected input.

## Tips and Tricks
- When updating member information, only include fields that need to change to avoid unnecessary updates and potential errors.
- Use the search endpoint effectively by providing specific filters to narrow results, improving performance and relevance.
- For profile picture management, ensure the uploaded file is an image format like JPEG or PNG to avoid upload failures.
- Handle favorite operations carefully by checking for existing favorites before adding to prevent 400 errors.
- When working with managed members, confirm user roles and permissions to avoid unauthorized access issues.