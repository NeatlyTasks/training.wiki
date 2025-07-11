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
This section summarizes key changes to the Members API and related schemas based on the last three commits. Changes are presented in reverse chronological order by date, focusing on user-facing impacts such as new features, modifications, or breaking changes that may require updates to client applications.

- **July 11, 2025**:
  - Minor updates to documentation in existing endpoints; no changes to API behavior or schemas.
  - Minor updates to documentation in existing endpoints; no changes to API behavior or schemas.

- **July 10, 2025**:
  - Added support for creating and managing child members, including a new endpoint for managed member creation.
  - **Breaking Change:** Updated request and response schemas for member creation and updates, introducing new fields and constraints that may require changes to client-side code.
  - Added endpoints and logic for retrieving and managing member relationships, such as managed members and managers.
  - Enhanced update endpoints with restrictions on certain fields for managed members.

## Overview
The Members endpoint provides functionality for managing user accounts within the Neatly backend API. It supports creating, updating, deleting, and searching member profiles, as well as features like favorites and profile picture management. This helps users personalize their experience and maintain household relationships efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available in the Members API. Endpoints are listed in a logical order based on common usage flows.

### 1. Create Member
- **Description**: Creates a new member account with provided details, ensuring uniqueness of username and email.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",      // Required: The member's first name
    "username": "john_doe",    // Required: Unique username, min 3 characters, alphanumeric and underscores only
    "password": "SecurePass123", // Required: Password, min 8 characters
    "last_name": "Doe",        // Optional: The member's last name
    "email": "john@example.com", // Optional: Valid email address
    "gender": "male",          // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 30,                 // Optional: Member's age, between 0 and 120
    "pin": "1234"              // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Member created successfully |
  | 400  | Bad Request       | Username or email already exists or invalid input |

### 2. Update Current Member
- **Description**: Updates the details of the currently authenticated member's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",      // Optional: The member's first name
    "last_name": "Doe",        // Optional: The member's last name
    "username": "john_doe_updated", // Optional: Unique username, min 3 characters, alphanumeric and underscores only
    "email": "john.updated@example.com", // Optional: Valid email address
    "password": "NewSecurePass", // Optional: New password, min 8 characters
    "gender": "male",          // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 31,                 // Optional: Member's age, between 0 and 120
    "active": true,            // Optional: Whether the member account is active
    "pin": "5678"              // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member updated successfully |
  | 400  | Bad Request       | Username or email already exists, or invalid update for managed members |
  | 404  | Not Found         | Member not found |

### 3. Update Member by ID
- **Description**: Updates a specific member's details by their ID, with authorization checks to ensure the user can modify the member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "John",      // Optional: The member's first name
    "last_name": "Doe",        // Optional: The member's last name
    "username": "john_doe_updated", // Optional: Unique username, min 3 characters, alphanumeric and underscores only
    "email": "john.updated@example.com", // Optional: Valid email address
    "password": "NewSecurePass", // Optional: New password, min 8 characters
    "gender": "male",          // Optional: Member's gender (e.g., "male", "female", "other")
    "age": 31,                 // Optional: Member's age, between 0 and 120
    "active": true,            // Optional: Whether the member account is active
    "pin": "5678"              // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member updated successfully |
  | 400  | Bad Request       | Username or email already exists, or invalid update for managed members |
  | 403  | Forbidden         | Not authorized to update this member |
  | 404  | Not Found         | Member not found |

### 4. Delete Current Member
- **Description**: Deletes the account of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed, as the endpoint operates on the authenticated user.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Member deleted successfully |
  | 404  | Not Found         | Member not found |

### 5. Get Current Member
- **Description**: Retrieves the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed, as the endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member details returned successfully |
  | 404  | Not Found         | Member not found |

### 6. Search Members
- **Description**: Searches for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id": 123,                 // Optional: Member ID to search by
    "first_name": "John",      // Optional: First name filter
    "last_name": "Doe",        // Optional: Last name filter
    "username": "john_doe",    // Optional: Username filter, min 3 characters, alphanumeric and underscores only
    "email": "john@example.com", // Optional: Email filter
    "role": "adult",           // Optional: Member role filter (e.g., "adult", "child")
    "gender": "male",          // Optional: Gender filter (e.g., "male", "female", "other")
    "age": 30,                 // Optional: Age filter, between 0 and 120
    "active": true             // Optional: Active status filter
  }
  ```
  If no body is provided, all members are returned.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching members returned |
  | 404  | Not Found         | Member not found when searching by ID |

### 7. Add Favorite
- **Description**: Adds a favorite entity (e.g., task or project) for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**:
  ```jsonc
  {
    "favoritable_type": "task", // Required: Type of the entity to favorite (e.g., "task", "project")
    "favoritable_id": 456       // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Favorite added successfully |
  | 400  | Bad Request       | Favorite already exists |

### 8. Delete Favorite
- **Description**: Deletes a favorite entity for the current user based on its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
  Query parameters: `favoritable_type` (string, required) and `favoritable_id` (integer, required).
- **Request Body**: No request body is needed; use query parameters for input.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Favorite deleted successfully |
  | 404  | Not Found         | Favorite not found |

### 9. Upload Profile Picture
- **Description**: Uploads or updates the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: This endpoint uses multipart/form-data. Provide a file in the request body with the key "file".
  ```jsonc
  {
    "file": <file_upload>      // Required: The profile picture file (e.g., image/jpeg)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture uploaded and member updated |
  | 400  | Bad Request       | Invalid file or upload error |

### 10. Delete Profile Picture
- **Description**: Deletes the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture deleted and member updated |
  | 400  | Bad Request       | No profile picture to delete |

### 11. Create Managed Member
- **Description**: Creates a new managed member (e.g., a child account) and assigns the current user as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**:
  ```jsonc
  {
    "first_name": "ChildName", // Required: The managed member's first name
    "last_name": "LastName",   // Optional: The managed member's last name
    "gender": "other",         // Optional: Managed member's gender (e.g., "male", "female", "other")
    "age": 10                  // Optional: Managed member's age, between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Managed member created successfully |
  | 400  | Bad Request       | Email already exists or invalid input |
  | 403  | Forbidden         | Not authorized to create managed members |

### 12. Get Managed Members for Current User
- **Description**: Retrieves a list of members managed by the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members returned |

### 13. Get Managed Members by Member ID
- **Description**: Retrieves a list of managed members for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members returned |
  | 403  | Forbidden         | Not authorized to view this member's managed members |
  | 404  | Not Found         | Member not found |

### 14. Get Managers for Current User
- **Description**: Retrieves a list of managers for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers returned |

### 15. Get Managers by Member ID
- **Description**: Retrieves a list of managers for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers returned |
  | 403  | Forbidden         | Not authorized to view this member's managers |
  | 404  | Not Found         | Member not found |

### 16. Add Manager to Member
- **Description**: Assigns a new manager to a specified managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed; use path parameters for member_id and manager_id.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Manager assigned successfully |
  | 400  | Bad Request       | Manager already assigned |
  | 403  | Forbidden         | Not authorized to manage this member |
  | 404  | Not Found         | Member or manager not found |

## Error Handling
Common errors when using the Members API include authentication issues, validation failures, and authorization restrictions. Here are some examples and troubleshooting steps:
- **400 Bad Request**: Occurs if input data violates constraints, such as duplicate usernames or emails. Ensure all required fields are provided and meet schema constraints (e.g., minimum length for passwords). Check the response detail for specific reasons.
- **403 Forbidden**: Happens when a user lacks permission, such as attempting to update another member's details without authorization. Verify the user's role and relationships (e.g., ensure they are a manager for managed members).
- **404 Not Found**: Returned if a member or favorite does not exist. Confirm that IDs or other identifiers are correct and that the resource has not been deleted.
- **General Troubleshooting**: Always include proper authentication headers. For search or update operations, test with minimal fields first. If errors persist, review the API response details for clues and ensure client code aligns with the latest schemas.

## Tips and Tricks
- Use the search endpoint with optional filters to efficiently retrieve specific members without fetching all data.
- When updating member details, only include fields that need to change to avoid unnecessary requests and potential errors.
- For profile picture management, ensure the uploaded file is in a supported image format to prevent bad request errors.
- Handle favorite operations carefully by checking for existence before adding or removing to avoid conflict errors.
- Leverage the managed member features for household scenarios, ensuring only authorized users perform actions like adding managers.