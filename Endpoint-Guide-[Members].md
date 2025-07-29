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
This section summarizes the key changes to the Members API based on the last three commits that modified relevant files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **July 11, 2025**:
  - Minor updates to documentation in docstrings for member update and managed member creation endpoints; no functional changes or impact on API usage.
- **July 11, 2025**:
  - Minor documentation update in the docstring for the managed member creation endpoint; no changes to behavior or schema.
- **July 10, 2025**:
  - Added new endpoints for managing child members, including creation and retrieval.
  - **Breaking Change:** Updated authorization logic in the member update endpoint, which may restrict access and require client updates to handle new permission checks.
  - **Breaking Change:** Introduced new schemas for managed members, potentially requiring changes in request bodies for related operations.

## Overview
The Members endpoint provides functionality for managing user profiles within the Neatly application, including creating and updating accounts, handling favorites, and managing profile pictures. This feature supports personalized user experiences and household relationships, enhancing collaboration and organization. For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Members API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Member
- **Description**: Register a new member account with details such as username, email, and password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",                  // Required: User's first name
    "username": "john_doe",                // Required: Unique username, min 3 characters, alphanumeric and underscores
    "password": "SecurePass123!",          // Required: Password, min 8 characters
    "last_name": "Doe",                    // Optional: User's last name
    "email": "john@example.com",           // Optional: User's email address
    "gender": "male",                      // Optional: User's gender (e.g., "male" or "female")
    "age": 30,                             // Optional: User's age, between 0 and 120
    "pin": "1234"                          // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member account successfully created. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized to perform this action. |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",                  // Optional: Updated first name
    "last_name": "Smith",                  // Optional: Updated last name
    "username": "john_smith",              // Optional: Updated username, must be unique
    "email": "john.smith@example.com",     // Optional: Updated email, must be unique
    "password": "NewSecurePass!",          // Optional: Updated password, min 8 characters
    "gender": "male",                      // Optional: Updated gender
    "age": 31,                             // Optional: Updated age, between 0 and 120
    "active": true,                        // Optional: Update account status
    "pin": "5678"                          // Optional: Updated PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to update (e.g., for managed members). |
  | 404  | Not Found     | Member not found. |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "Jane",                  // Optional: Updated first name
    "last_name": "Doe",                    // Optional: Updated last name
    "username": "jane_doe",                // Optional: Updated username, must be unique
    "email": "jane@example.com",           // Optional: Updated email, must be unique
    "password": "SecurePass123!",          // Optional: Updated password, min 8 characters
    "gender": "female",                    // Optional: Updated gender
    "age": 28,                             // Optional: Updated age, between 0 and 120
    "active": false,                       // Optional: Update account status
    "pin": "4321"                          // Optional: Updated PIN
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to update this member. |
  | 404  | Not Found     | Member not found. |

### 4. Delete Current Member
- **Description**: Delete the account of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed, as this endpoint operates on the authenticated user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member deleted successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: Retrieve the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed, as this endpoint uses authentication to identify the user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: Search for members based on filters or return all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id": 123,                           // Optional: Member ID to search by
    "first_name": "John",                // Optional: First name filter
    "last_name": "Doe",                  // Optional: Last name filter
    "username": "john_doe",              // Optional: Username filter
    "email": "john@example.com",         // Optional: Email filter
    "role": "adult",                     // Optional: Role filter (e.g., "adult" or "child")
    "gender": "male",                    // Optional: Gender filter
    "age": 30,                           // Optional: Age filter
    "active": true                       // Optional: Active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 400  | Bad Request   | Invalid search criteria. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | No members found for the given ID. |

### 7. Add Favorite
- **Description**: Mark an entity (e.g., task or project) as a favorite for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**:
  ```jsonc
  {
    "favoritable_type": "task",          // Required: Type of entity to favorite (e.g., "task", "project")
    "favoritable_id": 456                // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully. |
  | 400  | Bad Request   | Favorite already exists or invalid input. |
  | 401  | Unauthorized  | Authentication failed. |

### 8. Delete Favorite
- **Description**: Remove a favorite entity for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed; use query parameters for entity type and ID.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Favorite not found. |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: This endpoint uses multipart/form-data. Provide a file in the "file" field; no JSON body is used.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded and member updated. |
  | 400  | Bad Request   | Invalid file or no file provided. |
  | 401  | Unauthorized  | Authentication failed. |

### 10. Delete Profile Picture
- **Description**: Remove the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted and member updated. |
  | 400  | Bad Request   | No profile picture exists to delete. |
  | 401  | Unauthorized  | Authentication failed. |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., a child account) with the current user as manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "ChildName",           // Required: First name of the managed member
    "last_name": "LastName",             // Optional: Last name
    "gender": "female",                  // Optional: Gender
    "age": 10                            // Optional: Age, between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email already exists. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Only adults can create managed members. |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of managed members for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |
  | 401  | Unauthorized  | Authentication failed. |

### 13. Get Managed Members by Member ID
- **Description**: Retrieve managed members for a specified member ID, with household-based authorization.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to view (e.g., not in same household). |
  | 404  | Not Found     | Member not found. |

### 14. Get Managers for Current User
- **Description**: Retrieve a list of managers for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |
  | 401  | Unauthorized  | Authentication failed. |

### 15. Get Managers by Member ID
- **Description**: Retrieve managers for a specified member ID, with household-based authorization.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to view (e.g., not in same household). |
  | 404  | Not Found     | Member not found. |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed; use path parameters for member and manager IDs.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully. |
  | 400  | Bad Request   | Manager already assigned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 404  | Not Found     | Member or manager not found. |

## Error Handling
Common errors when using the Members API include:
- **400 Bad Request**: Occurs due to invalid input, such as duplicate usernames or emails, or missing required fields. Troubleshooting: Validate input data against the schema and ensure uniqueness checks are performed before sending requests.
- **401 Unauthorized**: Indicates authentication failure, often from missing or invalid credentials. Troubleshooting: Ensure the user is logged in and the access token is valid; refer to the Security Guide for authentication setup.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update another member's details without authorization. Troubleshooting: Check user roles and household affiliations; only managers or the member themselves can perform certain actions.
- **404 Not Found**: Returned when a member or favorite does not exist. Troubleshooting: Verify the ID or search criteria and handle cases where resources may have been deleted.
Always review response details for specific error messages to guide debugging.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific members without fetching all data.
- When updating member details, only include fields that need to change to minimize data transfer and avoid unnecessary errors.
- Ensure passwords meet complexity requirements (e.g., minimum length) to prevent 400 errors during creation or updates.
- For profile picture management, handle file uploads carefully, ensuring the file is in an acceptable format to avoid bad request errors.
- Test endpoints with authentication to understand permission boundaries, especially for managed member features.