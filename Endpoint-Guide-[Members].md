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
This section summarizes key changes to the Members API based on the last three commits that modified relevant files. Changes are presented in reverse chronological order by date, focusing on impacts to API usage.

- **August 03, 2025**:
  - **Breaking Change:** Endpoint paths now include trailing slashes (e.g., /me/ instead of /me); update all API requests to match the new path format to avoid 404 errors.
  - Minor updates to documentation and internal models; no additional changes affect API behavior.

- **July 28, 2025**:
  - Internal model updates added new relationships; no changes to endpoints, request/response schemas, or user interactions.

## Overview
The Members endpoint provides functionality for managing user accounts and related features in the Neatly backend API. It supports creating, updating, deleting, and retrieving member information, as well as handling favorites, profile pictures, and managed member relationships. This helps users maintain personalized profiles and manage interactions within households efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members feature. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Member
- **Description**: Register a new member account with required details like username and password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object is required for creating a member. Below is an example with all possible attributes:
  ```jsonc
  {
    "first_name": "John",       // Required: The member's first name
    "username": "john_doe",     // Required: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "password": "SecurePass123",// Required: Password, minimum length of 8 characters
    "last_name": "Doe",         // Optional: The member's last name
    "email": "john@example.com",// Optional: Email address
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 30,                  // Optional: Age, must be between 0 and 120
    "pin": "1234"               // Optional: PIN code for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object is required, but fields are optional. Only provide fields that need updating:
  ```jsonc
  {
    "first_name": "John",       // Optional: The member's first name
    "last_name": "Doe",         // Optional: The member's last name
    "username": "john_doe_new", // Optional: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Email address
    "password": "NewSecurePass",// Optional: New password, minimum length of 8 characters
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 31,                  // Optional: Age, must be between 0 and 120
    "active": true,             // Optional: Whether the member account is active
    "pin": "5678"               // Optional: PIN code for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 404  | Not Found     | Member not found. |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member; fields are optional:
  ```jsonc
  {
    "first_name": "John",       // Optional: The member's first name
    "last_name": "Doe",         // Optional: The member's last name
    "username": "john_doe_new", // Optional: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Email address
    "password": "NewSecurePass",// Optional: New password, minimum length of 8 characters
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 31,                  // Optional: Age, must be between 0 and 120
    "active": true,             // Optional: Whether the member account is active
    "pin": "5678"               // Optional: PIN code for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 403  | Forbidden     | Not authorized to update this member. |
  | 404  | Not Found     | Member not found. |

### 4. Delete Current Member
- **Description**: Permanently delete the currently authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed, as the operation acts on the authenticated user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member deleted successfully. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: Retrieve the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed, as the endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned successfully. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: Search for members based on filters or return all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**: A JSON object is optional; if provided, it contains search filters. If no body is sent, all members are returned:
  ```jsonc
  {
    "id": 123,                  // Optional: Member ID to search by
    "first_name": "John",       // Optional: First name filter
    "last_name": "Doe",         // Optional: Last name filter
    "username": "john_doe",     // Optional: Username filter, minimum length of 3 characters, alphanumeric and underscores only
    "email": "john@example.com",// Optional: Email filter
    "role": "adult",            // Optional: Role filter, either "child" or "adult"
    "gender": "male",           // Optional: Gender filter, either "male" or "female"
    "age": 30,                  // Optional: Age filter, must be between 0 and 120
    "active": true              // Optional: Active status filter
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 404  | Not Found     | No member found for the specified ID. |

### 7. Add Favorite
- **Description**: Mark an entity (e.g., a task or project) as a favorite for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**: A JSON object is required to specify the entity to favorite:
  ```jsonc
  {
    "favoritable_type": "task", // Required: Type of the entity to favorite, e.g., "task" or "project"
    "favoritable_id": 456       // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully. |
  | 400  | Bad Request   | Favorite already exists or invalid input. |

### 8. Delete Favorite
- **Description**: Remove a favorite entity for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed; use query parameters for the entity type and ID.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully. |
  | 404  | Not Found     | Favorite not found. |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: Expects multipart/form-data; use a file upload mechanism. The schema includes a file field:
  ```jsonc
  {
    "file": "profile.jpg"       // Required: The profile picture file (not JSON; use multipart/form-data for upload)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded and member updated. |
  | 400  | Bad Request   | Invalid file or upload error. |

### 10. Delete Profile Picture
- **Description**: Remove the profile picture for the current member.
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

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., for child accounts) with the current user as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: A JSON object is required; no username or password is needed for managed members:
  ```jsonc
  {
    "first_name": "ChildName",  // Required: The managed member's first name
    "last_name": "LastName",    // Optional: The managed member's last name
    "gender": "female",         // Optional: Gender, either "male" or "female"
    "age": 10                   // Optional: Age, must be between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email already exists. |
  | 403  | Forbidden     | Not authorized to create managed members (e.g., user not an adult). |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of managed members for the authenticated user.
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

### 13. Get Managed Members by Member ID
- **Description**: Retrieve managed members for a specified member ID, with authorization checks.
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
  | 403  | Forbidden     | Not authorized to view this member's managed members. |
  | 404  | Not Found     | Member not found. |

### 14. Get Managers for Current User
- **Description**: Retrieve a list of managers for the authenticated user.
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

### 15. Get Managers by Member ID
- **Description**: Retrieve managers for a specified member ID, with authorization checks.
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
  | 403  | Forbidden     | Not authorized to view this member's managers. |
  | 404  | Not Found     | Member not found. |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member by their IDs.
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
  | 400  | Bad Request   | Manager already assigned or invalid input. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 404  | Not Found     | Member or manager not found. |

## Error Handling
Common errors when using the Members endpoints include:
- **400 Bad Request**: Occurs for invalid input, such as duplicate usernames or emails, or failing validation constraints (e.g., password too short). Troubleshooting: Verify all required fields are provided and meet constraints; check for existing usernames or emails before submitting.
- **403 Forbidden**: Happens when a user lacks permission, such as trying to update or manage a member not owned or authorized. Troubleshooting: Ensure the user is logged in and has the correct role or relationship (e.g., only adults can create managed members).
- **404 Not Found**: Returned if a member or favorite does not exist. Troubleshooting: Confirm the ID or search criteria is correct and the resource was not deleted.
- General network errors: Ensure authentication is valid and the API is accessible; refer to the Security Guide for authentication troubleshooting.

## Tips and Tricks
- Always include authentication in requests to avoid 401 Unauthorized errors; use the Security Guide for setup.
- For updates, only send changed fields in the request body to minimize data transfer and reduce errors.
- Use the search endpoint for flexible querying; omit the body to retrieve all members if needed.
- Handle profile picture uploads with multipart/form-data for reliability.
- When adding or removing favorites, ensure entity types and IDs are accurate to prevent 400 or 404 errors.
- Test endpoints in a development environment first to handle potential breaking changes, such as path updates.