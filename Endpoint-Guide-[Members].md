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
This section summarizes changes to the Members API based on the last 3 commits. Only one commit affected the API files, with no changes to the schema files.

- **July 11, 2025**
  - Minor updates to docstrings for the update member and create managed member endpoints to improve clarity and readability. No functional changes or impacts to API usage.

## Overview
The Members endpoint provides functionality for managing user accounts, including creating, updating, and deleting member profiles, as well as handling favorites and managed member relationships. This API supports user authentication and personalization features in the Neatly application, ensuring secure and efficient management of member data.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Member
- **Description**: Create a new member account with provided details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",          // Required: The member's first name
    "username": "john_doe",        // Required: Unique username, min 3 characters, alphanumeric and underscores only
    "password": "SecurePass123",   // Required: Password, min 8 characters
    "last_name": "Doe",            // Optional: The member's last name
    "email": "john@example.com",   // Optional: Valid email address
    "gender": "male",              // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 30,                     // Optional: Member's age, between 0 and 120
    "pin": "1234"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to perform this action |
  | 404  | Not Found     | Resource not found |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",          // Optional: The member's first name
    "last_name": "Doe",            // Optional: The member's last name
    "username": "john_doe_updated",// Optional: Unique username, min 3 characters, alphanumeric and underscores only
    "email": "john.updated@example.com", // Optional: Valid email address
    "password": "NewSecurePass123",// Optional: New password, min 8 characters
    "gender": "male",              // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 31,                     // Optional: Member's age, between 0 and 120
    "active": true,                // Optional: Whether the member account is active
    "pin": "5678"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized or attempting to update restricted fields |
  | 404  | Not Found     | Member not found |

### 3. Update Member by ID
- **Description**: Update a member's details by specifying their ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",          // Optional: The member's first name
    "last_name": "Doe",            // Optional: The member's last name
    "username": "john_doe_updated",// Optional: Unique username, min 3 characters, alphanumeric and underscores only
    "email": "john.updated@example.com", // Optional: Valid email address
    "password": "NewSecurePass123",// Optional: New password, min 8 characters
    "gender": "male",              // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 31,                     // Optional: Member's age, between 0 and 120
    "active": true,                // Optional: Whether the member account is active
    "pin": "5678"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized to update this member |
  | 404  | Not Found     | Member not found |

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
  | 204  | No Content    | Member deleted successfully |
  | 401  | Unauthorized  | Authentication failed |
  | 404  | Not Found     | Member not found |

### 5. Get Current Member
- **Description**: Retrieve the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed, as this endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned successfully |
  | 401  | Unauthorized  | Authentication failed |
  | 404  | Not Found     | Member not found |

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
    "id": 123,                     // Optional: Member ID to search by
    "first_name": "John",          // Optional: First name filter
    "last_name": "Doe",            // Optional: Last name filter
    "username": "john_doe",        // Optional: Username filter, min 3 characters, alphanumeric and underscores only
    "email": "john@example.com",   // Optional: Email filter
    "role": "adult",               // Optional: Member role filter (e.g., "adult", "child")
    "gender": "male",              // Optional: Gender filter (e.g., "male", "female", "other")
    "age": 30,                     // Optional: Age filter, between 0 and 120
    "active": true                 // Optional: Active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned |
  | 400  | Bad Request   | Invalid search criteria |
  | 401  | Unauthorized  | Authentication failed |
  | 404  | Not Found     | No members found for the given ID |

### 7. Add Favorite
- **Description**: Add a favorite entity (e.g., task or project) for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**:
  ```jsonc
  {
    "favoritable_type": "task",    // Required: Type of the entity to favorite (e.g., "task", "project")
    "favoritable_id": 456          // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully |
  | 400  | Bad Request   | Favorite already exists or invalid input |
  | 401  | Unauthorized  | Authentication failed |

### 8. Delete Favorite
- **Description**: Delete a favorite entity for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed; use query parameters for `favoritable_type` and `favoritable_id`.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully |
  | 401  | Unauthorized  | Authentication failed |
  | 404  | Not Found     | Favorite not found |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: This endpoint uses multipart/form-data. The request body should include a file upload with the key "file". In JSONC format for illustration:
  ```jsonc
  {
    "file": "profile_picture.jpg"  // Required: The profile picture file (e.g., JPEG or PNG)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded and member updated |
  | 400  | Bad Request   | Invalid file or no file provided |
  | 401  | Unauthorized  | Authentication failed |

### 10. Delete Profile Picture
- **Description**: Delete the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted and member updated |
  | 400  | Bad Request   | No profile picture exists to delete |
  | 401  | Unauthorized  | Authentication failed |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., for child accounts) with the current user as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "ChildName",     // Required: The managed member's first name
    "last_name": "FamilyName",     // Optional: The managed member's last name
    "gender": "female",            // Optional: Managed member's gender (e.g., "male", "female", "other")
    "age": 10                      // Optional: Managed member's age, between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully |
  | 400  | Bad Request   | Invalid input or email already exists |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | User not authorized (e.g., not an adult) |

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
  | 200  | OK            | List of managed members returned |
  | 401  | Unauthorized  | Authentication failed |

### 13. Get Managed Members by Member ID
- **Description**: Retrieve a list of managed members for a specified member ID, with household authorization.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | Not authorized to view this member's managed members |
  | 404  | Not Found     | Member not found |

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
  | 200  | OK            | List of managers returned |
  | 401  | Unauthorized  | Authentication failed |

### 15. Get Managers by Member ID
- **Description**: Retrieve a list of managers for a specified member ID, with household authorization.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | Not authorized to view this member's managers |
  | 404  | Not Found     | Member not found |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed; member ID and manager ID are in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully |
  | 400  | Bad Request   | Manager already assigned |
  | 401  | Unauthorized  | Authentication failed |
  | 403  | Forbidden     | Not authorized to manage this member |
  | 404  | Not Found     | Member or manager not found |

## Error Handling
Common errors when using the Members API include authentication issues, invalid input, and authorization failures. Here are some troubleshooting steps:
- **401 Unauthorized**: Ensure the user is logged in and providing a valid authentication token. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication setup.
- **400 Bad Request**: Verify that all required fields are provided and meet constraints (e.g., unique usernames, valid email formats). For example, when creating a member, ensure the username is at least 3 characters and contains only alphanumeric characters and underscores.
- **403 Forbidden**: Confirm the user has the necessary permissions, such as being an adult to create managed members or being in the same household to access related data.
- **404 Not Found**: Double-check the member ID or other identifiers in the request. This error often occurs when querying non-existent resources.
- **General Advice**: Always validate request data before sending it. If errors persist, review response details for specific messages and adjust the request accordingly.

## Tips and Tricks
- **Efficient Updates**: When updating member details, only include fields that need to change to minimize data transfer and potential errors.
- **Search Optimization**: Use the search endpoint with specific filters to reduce the amount of data returned, improving performance for large datasets.
- **Favorite Management**: Track favorite entities using consistent `favoritable_type` and `favoritable_id` values to avoid duplicates and simplify deletion.
- **Profile Picture Handling**: Ensure uploaded files are in supported formats (e.g., JPEG, PNG) to prevent upload errors. After deletion, refresh the user data to update the profile picture URL.
- **Authorization Best Practices**: For endpoints involving managed members, verify household relationships in advance to handle potential 403 errors gracefully.