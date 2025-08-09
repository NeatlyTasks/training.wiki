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
This section summarizes the key changes to the Members API based on the last three commits that affected the API endpoints or schemas. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **August 8, 2025**:
  - Updated the profile picture URL handling in responses for better consistency.
  - **Breaking Change:** Changed the data type for the profile picture URL in response schemas, which may require updates to client-side parsing or validation logic.
- **August 3, 2025**:
  - **Breaking Change:** Added trailing slashes to endpoint paths (e.g., /me/ instead of /me), necessitating updates to API request URLs to maintain compatibility.
  - Ensured consistent path formatting across endpoints for improved routing.
- **July 11, 2025**:
  - Made minor updates to endpoint descriptions, with no changes to functionality or schemas.

## Overview
The Members endpoint provides tools for managing user accounts, including creating and updating profiles, handling favorites, profile pictures, and managed member relationships (e.g., for child accounts). This feature enhances user personalization and organization within the Neatly application, allowing for secure and efficient account management. For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Member
- **Description**: Register a new member account with the provided details. This endpoint handles user registration and ensures uniqueness of username and email.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: This endpoint requires a JSON body with member details. The example below includes all possible attributes with comments indicating if they are required or optional and any constraints.
  ```jsonc
  {
    "first_name": "John",          // Required: The first name of the member
    "username": "john_doe",        // Required: Unique username, minimum length 3, alphanumeric and underscores only
    "password": "SecurePass123",   // Required: Password, minimum length 8
    "last_name": "Doe",            // Optional: The last name of the member
    "email": "john@example.com",   // Optional: Unique email address
    "gender": "male",              // Optional: Gender, either "male" or "female"
    "age": 30,                     // Optional: Age of the member, between 0 and 120
    "pin": "1234"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created |
  | 400  | Bad Request   | Invalid input or duplicate username/email |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's account, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: This endpoint accepts an optional JSON body with fields to update. Only provided fields are changed.
  ```jsonc
  {
    "first_name": "John",          // Optional: The first name of the member
    "last_name": "Doe",            // Optional: The last name of the member
    "username": "john_doe_new",    // Optional: Unique username, minimum length 3, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Unique email address
    "password": "NewSecurePass",   // Optional: New password, minimum length 8
    "gender": "male",              // Optional: Gender, either "male" or "female"
    "age": 31,                     // Optional: Age of the member, between 0 and 120
    "active": true,                // Optional: Whether the member account is active
    "pin": "5678"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 404  | Not Found     | Member not found |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID. This is restricted to the member themselves or authorized managers.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, only provided fields are updated.
  ```jsonc
  {
    "first_name": "John",          // Optional: The first name of the member
    "last_name": "Doe",            // Optional: The last name of the member
    "username": "john_doe_new",    // Optional: Unique username, minimum length 3, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Unique email address
    "password": "NewSecurePass",   // Optional: New password, minimum length 8
    "gender": "male",              // Optional: Gender, either "male" or "female"
    "age": 31,                     // Optional: Age of the member, between 0 and 120
    "active": true,                // Optional: Whether the member account is active
    "pin": "5678"                  // Optional: PIN for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 403  | Forbidden     | Not authorized to update this member |
  | 404  | Not Found     | Member not found |

### 4. Delete Current Member
- **Description**: Permanently delete the currently authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the authenticated user.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully deleted |
  | 404  | Not Found     | Member not found |

### 5. Get Current Member
- **Description**: Retrieve the details of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed, as this endpoint uses the authenticated user's context.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned successfully |
  | 404  | Not Found     | Member not found |

### 6. Search Members
- **Description**: Search for members based on filters or return all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**: This endpoint accepts an optional JSON body with search filters. If no filters are provided, all members are returned.
  ```jsonc
  {
    "id": 123,                     // Optional: Member ID to search for a specific member
    "first_name": "John",          // Optional: First name to filter by
    "last_name": "Doe",            // Optional: Last name to filter by
    "username": "john_doe",        // Optional: Username to filter by
    "email": "john@example.com",   // Optional: Email to filter by
    "role": "adult",               // Optional: Role, either "child" or "adult"
    "gender": "male",              // Optional: Gender, either "male" or "female"
    "age": 30,                     // Optional: Age to filter by, between 0 and 120
    "active": true                 // Optional: Filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned |
  | 404  | Not Found     | No member found for the specified ID |

### 7. Add Favorite
- **Description**: Mark an entity (e.g., a task or project) as a favorite for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**: Requires a JSON body with the type and ID of the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task",    // Required: Type of the entity, e.g., "task", "project"
    "favoritable_id": 456          // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added |
  | 400  | Bad Request   | Favorite already exists |

### 8. Delete Favorite
- **Description**: Remove a favorite entity for the current user based on its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body Example**: No request body is needed; use query parameters for type and ID.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted |
  | 404  | Not Found     | Favorite not found |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: This endpoint uses multipart/form-data for file uploads. The schema includes a file field.
  ```jsonc
  {
    "file": "profile.jpg"          // Required: The profile picture file to upload (multipart/form-data)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded successfully |
  | 400  | Bad Request   | Invalid file or upload error |

### 10. Delete Profile Picture
- **Description**: Remove the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted successfully |
  | 400  | Bad Request   | No profile picture to delete |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., a child account) and assign the current user as a manager. Restricted to users with an adult role.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: Requires a JSON body with managed member details, excluding username and password.
  ```jsonc
  {
    "first_name": "ChildName",     // Required: The first name of the managed member
    "last_name": "LastName",       // Optional: The last name of the managed member
    "gender": "female",            // Optional: Gender, either "male" or "female"
    "age": 10                      // Optional: Age of the managed member, between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully |
  | 400  | Bad Request   | Invalid input or email already exists |
  | 403  | Forbidden     | Not authorized to create managed members |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of managed members for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned |

### 13. Get Managed Members by Member ID
- **Description**: Retrieve a list of managed members for a specified member ID, restricted to users in the same household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned |
  | 403  | Forbidden     | Not authorized to view this member's managed members |
  | 404  | Not Found     | Member not found |

### 14. Get Managers for Current User
- **Description**: Retrieve a list of managers for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned |

### 15. Get Managers by Member ID
- **Description**: Retrieve a list of managers for a specified member ID, restricted to users in the same household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned |
  | 403  | Forbidden     | Not authorized to view this member's managers |
  | 404  | Not Found     | Member not found |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member. Restricted to current managers of the member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as the member ID and manager ID are in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully |
  | 400  | Bad Request   | Manager already assigned |
  | 403  | Forbidden     | Not authorized to manage this member |
  | 404  | Not Found     | Member or manager not found |

## Error Handling
When using the Members API, common errors may occur due to invalid input, authorization issues, or resource conflicts. Here are some typical scenarios and troubleshooting steps:
- **400 Bad Request**: Often results from invalid data, such as duplicate usernames or emails. Ensure all required fields are provided and values meet constraints (e.g., minimum length for passwords). Check the response detail for specific error messages and correct the input accordingly.
- **403 Forbidden**: Indicates a lack of authorization, such as attempting to update another user's details without permission. Verify that the authenticated user has the necessary role or relationship (e.g., manager for managed members). Review authentication status and user roles.
- **404 Not Found**: Occurs when a member or favorite does not exist. Confirm that the ID or search criteria are correct, and handle cases where resources may have been deleted.
- **General Troubleshooting**: Always include proper authentication headers. If errors persist, test with minimal requests to isolate issues, and refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication best practices.

## Tips and Tricks
- **Authentication Management**: Always ensure the user is logged in before making requests, as most endpoints require authentication. Use the access token provided by the security endpoints to handle sessions effectively.
- **Efficient Updates**: When updating member details, only include changed fields in the request body to avoid unnecessary data transfer and potential errors.
- **Search Optimization**: For the search endpoint, start with broad queries and refine filters to improve performance and accuracy when retrieving member lists.
- **Profile Picture Handling**: When uploading files, ensure the file format is supported (e.g., JPEG, PNG) to avoid upload errors. After deletion, clear any cached URLs on the client side.
- **Managed Members Best Practices**: Use managed member endpoints for hierarchical relationships, such as parent-child accounts, and ensure only authorized users perform actions to maintain data integrity.