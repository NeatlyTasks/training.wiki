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
This section summarizes the key changes to the Members API and related schemas from the last three commits that affected user-facing aspects. Changes are listed in reverse chronological order based on commit timestamps.

- **September 09, 2025**:
  - Added field validation to handle empty strings as null in member creation, update, and search schemas. This ensures consistent data handling.
  - **Breaking Change:** Updated schemas may reject empty strings in requests; applications should send null or omit fields instead.

- **August 24, 2025**:
  - Introduced the active household ID field in member models and schemas, allowing users to specify an active household.
  - Made minor updates to managed member creation logic.
  - **Breaking Change:** New active household ID field added to member responses; ensure compatibility in data processing.

- **August 08, 2025**:
  - Simplified profile picture URL handling in responses to use a standard string format.
  - Updated authentication and response logic for profile picture endpoints.

## Overview
The Members endpoint manages user accounts, profiles, and relationships within the Neatly application. It supports features like creating and updating member details, managing favorites, and handling managed members (e.g., for family accounts). This helps provide personalized experiences and secure access to household features. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Members API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and possible HTTP responses.

### 1. Create Member
- **Description**: Register a new member account with required details like username and password. This is used for new user sign-ups.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object based on the member creation schema. The following example includes all possible attributes with comments indicating required or optional status and constraints.
  ```jsonc
  {
    "first_name": "John",            // Required: String, minimum length 1
    "username": "john_doe",          // Required: String, minimum length 3, alphanumeric with underscores
    "password": "SecurePass123!",    // Required: String, minimum length 8
    "last_name": "Doe",              // Optional: String, minimum length 1 if provided
    "email": "john@example.com",     // Optional: Valid email address if provided
    "gender": "male",                // Optional: Enum value, either "male" or "female"
    "age": 30,                       // Optional: Integer between 0 and 120
    "pin": "1234"                    // Optional: String, minimum length 1 if provided
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized to perform this action. |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's profile, such as name or email.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object based on the member update schema. All fields are optional, with comments on constraints.
  ```jsonc
  {
    "first_name": "John",            // Optional: String, minimum length 1 if provided
    "last_name": "Doe",              // Optional: String, minimum length 1 if provided
    "username": "john_doe_updated",  // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.updated@example.com", // Optional: Valid email address if provided
    "password": "NewSecurePass!",    // Optional: String, minimum length 8 if provided
    "gender": "male",                // Optional: Enum value, either "male" or "female"
    "age": 31,                       // Optional: Integer between 0 and 120
    "active": true,                  // Optional: Boolean indicating member status
    "pin": "5678",                   // Optional: String, minimum length 1 if provided
    "active_household_id": 1        // Optional: Positive integer representing household ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized or attempting to update restricted fields. |
  | 404  | Not Found     | Member not found. |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID. Only the member themselves or authorized managers can perform this action.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, all fields optional.
  ```jsonc
  {
    "first_name": "John",            // Optional: String, minimum length 1 if provided
    "last_name": "Doe",              // Optional: String, minimum length 1 if provided
    "username": "john_doe_updated",  // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.updated@example.com", // Optional: Valid email address if provided
    "password": "NewSecurePass!",    // Optional: String, minimum length 8 if provided
    "gender": "male",                // Optional: Enum value, either "male" or "female"
    "age": 31,                       // Optional: Integer between 0 and 120
    "active": true,                  // Optional: Boolean indicating member status
    "pin": "5678",                   // Optional: String, minimum length 1 if provided
    "active_household_id": 1        // Optional: Positive integer representing household ID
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
- **Description**: Permanently delete the authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed for this endpoint.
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
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: Search for members based on filters or return all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**: A JSON object based on the member search schema. All fields are optional for flexible filtering.
  ```jsonc
  {
    "id": 1,                         // Optional: Positive integer for member ID
    "first_name": "John",            // Optional: String, minimum length 1 if provided
    "last_name": "Doe",              // Optional: String, minimum length 1 if provided
    "username": "john_doe",          // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john@example.com",     // Optional: Valid email address if provided
    "role": "adult",                 // Optional: Enum value, either "child" or "adult"
    "gender": "male",                // Optional: Enum value, either "male" or "female"
    "age": 30,                       // Optional: Integer between 0 and 120
    "active": true,                  // Optional: Boolean indicating member status
    "active_household_id": 1        // Optional: Positive integer representing household ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 400  | Bad Request   | Invalid search criteria. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | No members found for the specified ID. |

### 7. Add Favorite
- **Description**: Mark an entity (e.g., a task or project) as a favorite for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**: A JSON object specifying the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task",      // Required: String, e.g., "task", "project"
    "favoritable_id": 123            // Required: Integer, ID of the entity to favorite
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
- **Description**: Upload or update the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: Use multipart/form-data for file upload. The schema expects a file field.
  - No JSON body; send a file using the `file` key.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded successfully. |
  | 400  | Bad Request   | Invalid file or no file provided. |
  | 401  | Unauthorized  | Authentication failed. |

### 10. Delete Profile Picture
- **Description**: Remove the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted successfully. |
  | 400  | Bad Request   | No profile picture exists to delete. |
  | 401  | Unauthorized  | Authentication failed. |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., a child account) with the current user as a manager. Restricted to adult users.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: A JSON object based on the managed member creation schema.
  ```jsonc
  {
    "first_name": "Child",           // Required: String, minimum length 1
    "last_name": "User",             // Optional: String, minimum length 1 if provided
    "gender": "female",              // Optional: Enum value, either "male" or "female"
    "age": 10                        // Optional: Integer between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email conflict. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User not authorized (e.g., not an adult). |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of managed members for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |
  | 401  | Unauthorized  | Authentication failed. |

### 13. Get Managed Members by Member ID
- **Description**: Retrieve managed members for a specified member ID, if the user is authorized (e.g., same household).
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to view this member's managed members. |
  | 404  | Not Found     | Member not found. |

### 14. Get Managers for Current User
- **Description**: Retrieve a list of managers for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |
  | 401  | Unauthorized  | Authentication failed. |

### 15. Get Managers by Member ID
- **Description**: Retrieve managers for a specified member ID, if the user is authorized (e.g., same household).
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to view this member's managers. |
  | 404  | Not Found     | Member not found. |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member. Only authorized users (e.g., current managers) can perform this.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully. |
  | 400  | Bad Request   | Manager already assigned or invalid input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 404  | Not Found     | Member or manager not found. |

## Error Handling
When using the Members API, common errors may occur due to authentication issues, invalid input, or resource conflicts. Here are some typical errors and troubleshooting steps:

- **401 Unauthorized**: This indicates an authentication failure. Ensure the user is logged in and providing a valid access token. Check the [Security Guide](Endpoint-Guide-[Security]) for authentication setup and token refresh.
- **403 Forbidden**: Occurs when the user lacks permission, such as trying to update another member's details without authorization. Verify the user's role and relationships (e.g., manager status) before making requests.
- **404 Not Found**: Happens if a member or favorite does not exist. Confirm the ID or search criteria are correct, and handle responses by checking for existence first.
- **400 Bad Request**: Often due to invalid data, like duplicate usernames or emails. Validate input against schema constraints (e.g., minimum lengths, formats) before sending requests. For password-related errors, ensure complexity rules are met.
- **General Troubleshooting**: Always include error details in logs for debugging. If issues persist, test with minimal requests to isolate problems, and ensure the API version is current.

## Tips and Tricks
- **Handle Optional Fields**: When constructing requests, omit optional fields if not needed to keep payloads concise and reduce error risks.
- **Use Search Effectively**: Leverage the search endpoint with filters to retrieve specific members efficiently, rather than fetching all and filtering client-side.
- **Authentication Best Practices**: Always use secure methods for authentication as described in the security guide. Refresh tokens proactively to avoid session expirations.
- **Profile Management**: When updating profiles, consider batching changes if multiple fields need updating to minimize API calls.
- **Error Resilience**: Implement retry logic for transient errors, but avoid retrying on client errors (4xx codes) as they indicate issues with the request itself.