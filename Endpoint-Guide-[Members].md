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
The Members API enables users to manage their profiles, search for other members, handle favorites, and manage relationships such as managers and managed members within the Neatly application. This includes features for user registration, profile updates, and social interactions, which support personalized experiences and household management.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Members API. Each endpoint is designed for specific use cases, such as creating or updating member information.

### 1. Create Member
- **Description**: This endpoint is used to register a new member in the Neatly application by providing essential details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object based on the member creation schema. The following example includes all possible attributes with comments indicating whether they are required or optional and any constraints.
  ```jsonc
  {
    "first_name": "John",            // Required; string with minimum length of 1
    "username": "john_doe",          // Required; string with minimum length of 3, alphanumeric and underscores only
    "password": "SecurePass123!",    // Required; string with minimum length of 8
    "last_name": "Doe",              // Optional; string with minimum length of 1
    "email": "john@example.com",     // Optional; valid email format
    "gender": "male",                // Optional; string enum (e.g., "male", "female", "other")
    "age": 30,                       // Optional; integer between 0 and 120 inclusive
    "pin": "1234"                    // Optional; string for PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Member was successfully created. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: This endpoint allows a user to update their own profile information, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object based on the member update schema. All fields are optional, and only provided fields are updated.
  ```jsonc
  {
    "first_name": "Jane",            // Optional; string with minimum length of 1
    "last_name": "Smith",            // Optional; string with minimum length of 1
    "username": "jane_smith",        // Optional; string with minimum length of 3, alphanumeric and underscores only
    "email": "jane@example.com",     // Optional; valid email format
    "password": "NewSecurePass!",    // Optional; string with minimum length of 8
    "gender": "female",              // Optional; string enum (e.g., "male", "female", "other")
    "age": 28,                       // Optional; integer between 0 and 120 inclusive
    "active": true,                  // Optional; boolean indicating member status
    "pin": "5678"                    // Optional; string for PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member was successfully updated. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 404  | Not Found         | Member does not exist. |

### 3. Update Member by ID
- **Description**: This endpoint allows updating a member's information by specifying their ID, with authorization checks to ensure only the member or their managers can make changes.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, all fields are optional.
  ```jsonc
  {
    "first_name": "Jane",            // Optional; string with minimum length of 1
    "last_name": "Smith",            // Optional; string with minimum length of 1
    "username": "jane_smith",        // Optional; string with minimum length of 3, alphanumeric and underscores only
    "email": "jane@example.com",     // Optional; valid email format
    "password": "NewSecurePass!",    // Optional; string with minimum length of 8
    "gender": "female",              // Optional; string enum (e.g., "male", "female", "other")
    "age": 28,                       // Optional; integer between 0 and 120 inclusive
    "active": true,                  // Optional; boolean indicating member status
    "pin": "5678"                    // Optional; string for PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member was successfully updated. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 403  | Forbidden         | User is not authorized to update this member. |
  | 404  | Not Found         | Member does not exist. |

### 4. Delete Current Member
- **Description**: This endpoint is used to delete the authenticated user's own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Member was successfully deleted. |
  | 404  | Not Found         | Member does not exist. |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the authenticated user, including profile information.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member details were successfully retrieved. |
  | 404  | Not Found         | Member does not exist. |

### 6. Search Members
- **Description**: This endpoint allows searching for members based on filters or returns all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**: A JSON object based on the search schema. All fields are optional, and only provided fields are used for filtering.
  ```jsonc
  {
    "id": 123,                       // Optional; positive integer for member ID
    "first_name": "John",            // Optional; string with minimum length of 1
    "last_name": "Doe",              // Optional; string with minimum length of 1
    "username": "john_doe",          // Optional; string with minimum length of 3, alphanumeric and underscores only
    "email": "john@example.com",     // Optional; valid email format
    "role": "adult",                 // Optional; string enum (e.g., "adult", "child")
    "gender": "male",                // Optional; string enum (e.g., "male", "female", "other")
    "age": 30,                       // Optional; integer between 0 and 120 inclusive
    "active": true                   // Optional; boolean indicating member status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching members returned. |
  | 404  | Not Found         | No member found for the specified ID. |

### 7. Add Favorite
- **Description**: This endpoint allows a user to mark an entity, such as a task or project, as a favorite.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**: A JSON object specifying the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task",      // Required; string indicating the type of entity (e.g., "task", "project")
    "favoritable_id": 456            // Required; integer ID of the entity
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Favorite was successfully added. |
  | 400  | Bad Request       | Favorite already exists. |

### 8. Delete Favorite
- **Description**: This endpoint removes a favorite entity for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed. Parameters are provided in the query string.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Favorite was successfully deleted. |
  | 404  | Not Found         | Favorite does not exist. |

### 9. Upload Profile Picture
- **Description**: This endpoint allows uploading or updating the profile picture for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body**: The request should use multipart/form-data with a file upload. Use the `file` field to send the image.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture was successfully uploaded or updated. |
  | 400  | Bad Request       | Invalid file or other error. |

### 10. Delete Profile Picture
- **Description**: This endpoint removes the profile picture for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture was successfully deleted. |
  | 400  | Bad Request       | No profile picture exists to delete. |

### 11. Create Managed Member
- **Description**: This endpoint allows an adult user to create a managed member, such as a child, and assign themselves as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: A JSON object based on the managed member creation schema.
  ```jsonc
  {
    "first_name": "ChildName",       // Required; string with minimum length of 1
    "last_name": "FamilyName",       // Optional; string with minimum length of 1
    "gender": "other",               // Optional; string enum (e.g., "male", "female", "other")
    "age": 10                        // Optional; integer between 0 and 120 inclusive
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Managed member was successfully created. |
  | 400  | Bad Request       | Invalid input or email already exists. |
  | 403  | Forbidden         | User is not authorized (e.g., not an adult). |

### 12. Get Managed Members for Current User
- **Description**: This endpoint retrieves a list of managed members for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members returned. |

### 13. Get Managed Members by Member ID
- **Description**: This endpoint retrieves managed members for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members returned. |
  | 403  | Forbidden         | User is not authorized to view. |
  | 404  | Not Found         | Member does not exist. |

### 14. Get Managers for Current User
- **Description**: This endpoint retrieves a list of managers for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers returned. |

### 15. Get Managers by Member ID
- **Description**: This endpoint retrieves managers for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers returned. |
  | 403  | Forbidden         | User is not authorized to view. |
  | 404  | Not Found         | Member does not exist. |

### 16. Add Manager to Member
- **Description**: This endpoint assigns a new manager to a managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed for this endpoint. Member ID and manager ID are part of the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Manager was successfully assigned. |
  | 400  | Bad Request       | Manager already assigned. |
  | 403  | Forbidden         | User is not authorized. |
  | 404  | Not Found         | Member or manager does not exist. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid, such as duplicate usernames or emails, or when required fields are missing. Check the request body for correctness and ensure all constraints (e.g., minimum lengths, formats) are met.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update or view details of a member not in their household or without proper role. Verify user authentication and roles before making requests.
- **404 Not Found**: Returned if the specified member or favorite does not exist. Confirm IDs and paths are accurate, and handle cases where resources may have been deleted.
- **General Troubleshooting**: Always include proper authentication headers. For file uploads, ensure the file type and size are supported. If errors persist, review API responses for detailed messages and consult the [Security Guide](Endpoint-Guide-[Security]) for authentication issues.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently find members without retrieving unnecessary data.
- When updating member information, only include fields that need to change to avoid overwriting unintended data.
- For favorite management, ensure the `favoritable_type` and `favoritable_id` are correctly specified to avoid errors.
- Handle profile picture uploads using multipart/form-data for reliability.
- Test endpoints in a development environment first to understand authorization rules, especially for managed member features.
- Cache member details when possible to reduce API calls for frequently accessed data like the current user's profile.