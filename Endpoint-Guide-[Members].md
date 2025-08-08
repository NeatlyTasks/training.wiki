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
  - [13. Get Managed Members by ID](#13-get-managed-members-by-id)
  - [14. Get Managers for Current User](#14-get-managers-for-current-user)
  - [15. Get Managers by ID](#15-get-managers-by-id)
  - [16. Add Manager to Member](#16-add-manager-to-member)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Members API based on the last three commits that affected the API and related schema files. Changes are listed in reverse chronological order, focusing on how they impact API usage.

- **August 08, 2025**:
  - Updated the format of profile picture URLs in member responses for better consistency across endpoints.
  - **Breaking Change:** Modified the response schema for profile picture URLs, which may require updates to how clients parse or handle these fields if they rely on specific data types.
  
- **August 03, 2025**:
  - **Breaking Change:** Added trailing slashes to several endpoint paths (e.g., /me/ instead of /me), which could cause errors in existing API calls and requires adjustments to request URLs.
  
- **July 11, 2025**:
  - Made minor updates to documentation, with no changes to API behavior or schemas that affect usage.

## Overview
The Members endpoint provides functionality for managing user accounts and related features in the Neatly backend API. It supports creating, updating, and retrieving member information, as well as handling favorites, profile pictures, and managed member relationships. This helps users maintain personalized profiles and manage household roles efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available in the Members API. Endpoints are listed in a logical order based on common workflows.

### 1. Create Member
- **Description**: Register a new member account with basic details. This is typically used for new user sign-ups.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object with member details. All attributes are based on the schema, with required fields marked.
  ```jsonc
  {
    "first_name": "John",       // Required: The member's first name, minimum length of 1 character
    "username": "john_doe",     // Required: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "password": "SecurePass123",// Required: Password, minimum length of 8 characters
    "last_name": "Doe",         // Optional: The member's last name, if provided
    "email": "john@example.com",// Optional: Email address, must be valid if provided
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 30,                  // Optional: Age, must be between 0 and 120
    "pin": "1234"               // Optional: PIN code, if needed for additional security
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created |
  | 400  | Bad Request   | Invalid input or duplicate username/email |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object with optional fields to update. Only provided fields are applied.
  ```jsonc
  {
    "first_name": "John",       // Optional: The member's first name, minimum length of 1 character
    "last_name": "Doe",         // Optional: The member's last name
    "username": "john_doe_new", // Optional: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Email address, must be valid if provided
    "password": "NewSecurePass",// Optional: New password, minimum length of 8 characters
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 31,                  // Optional: Age, must be between 0 and 120
    "active": true,             // Optional: Whether the member account is active
    "pin": "5678"               // Optional: PIN code, if updating
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated |
  | 400  | Bad Request   | Invalid input or duplicate username/email |
  | 404  | Not Found     | Member not found |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID. Only the member themselves or authorized managers can perform this action.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, with optional fields.
  ```jsonc
  {
    "first_name": "John",       // Optional: The member's first name, minimum length of 1 character
    "last_name": "Doe",         // Optional: The member's last name
    "username": "john_doe_new", // Optional: Unique username, minimum length of 3 characters, alphanumeric and underscores only
    "email": "new_email@example.com", // Optional: Email address, must be valid if provided
    "password": "NewSecurePass",// Optional: New password, minimum length of 8 characters
    "gender": "male",           // Optional: Gender, either "male" or "female"
    "age": 31,                  // Optional: Age, must be between 0 and 120
    "active": true,             // Optional: Whether the member account is active
    "pin": "5678"               // Optional: PIN code, if updating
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
- **Description**: Permanently delete the authenticated member's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint.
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
- **Request Body Example**: No request body is needed for this endpoint.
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
- **Request Body Example**: A JSON object with optional search filters.
  ```jsonc
  {
    "id": 123,                  // Optional: Member ID to search by
    "first_name": "John",       // Optional: First name filter
    "last_name": "Doe",         // Optional: Last name filter
    "username": "john_doe",     // Optional: Username filter, minimum length of 3 characters
    "email": "john@example.com",// Optional: Email filter, must be valid if provided
    "role": "adult",            // Optional: Role filter, either "child" or "adult"
    "gender": "male",           // Optional: Gender filter, either "male" or "female"
    "age": 30,                  // Optional: Age filter, must be between 0 and 120
    "active": true              // Optional: Active status filter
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
- **Request Body Example**: A JSON object specifying the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task", // Required: Type of the entity, e.g., "task" or "project"
    "favoritable_id": 456       // Required: ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added |
  | 400  | Bad Request   | Favorite already exists or invalid input |

### 8. Delete Favorite
- **Description**: Remove a favorite entity for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body Example**: No request body is needed; use query parameters for details.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted |
  | 404  | Not Found     | Favorite not found |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current member. Expects a file upload.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: Use multipart/form-data for file upload. The schema includes a file field.
  - Note: This endpoint uses form data, not JSON. Send a file with the key "file".
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully uploaded and member updated |
  | 400  | Bad Request   | Invalid file or no file provided |

### 10. Delete Profile Picture
- **Description**: Remove the profile picture for the current member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully deleted and member updated |
  | 400  | Bad Request   | No profile picture exists to delete |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., for child accounts) and assign the current user as a manager. Restricted to users with appropriate roles.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: A JSON object with managed member details.
  ```jsonc
  {
    "first_name": "ChildName",  // Required: The managed member's first name, minimum length of 1 character
    "last_name": "LastName",    // Optional: The managed member's last name
    "gender": "female",         // Optional: Gender, either "male" or "female"
    "age": 10                   // Optional: Age, must be between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member was successfully created |
  | 400  | Bad Request   | Invalid input or email already exists |
  | 403  | Forbidden     | Not authorized to create managed members |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of members managed by the current user.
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
  | 404  | Not Found     | No managed members found |

### 13. Get Managed Members by ID
- **Description**: Retrieve a list of managed members for a specified member ID, if authorized.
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
  | 404  | Not Found     | No managers found |

### 15. Get Managers by ID
- **Description**: Retrieve a list of managers for a specified member ID, if authorized.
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
- **Description**: Assign a new manager to a specified managed member. Requires authorization.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager was successfully assigned |
  | 400  | Bad Request   | Manager already assigned or invalid input |
  | 403  | Forbidden     | Not authorized to manage this member |
  | 404  | Not Found     | Member or manager not found |

## Error Handling
When using the Members API, common errors may occur due to invalid input, authentication issues, or resource conflicts. Here are some typical errors and troubleshooting steps:

- **400 Bad Request**: This often results from invalid data in the request body, such as missing required fields or duplicate values (e.g., username or email already exists). Ensure all required fields are provided and data conforms to constraints (e.g., minimum lengths, valid formats). Check the response detail for specific error messages.
  
- **403 Forbidden**: Indicates a lack of authorization, such as attempting to update or manage a member without proper permissions. Verify that the authenticated user has the correct role or relationship (e.g., only managers can create managed members). Review authentication status and user roles.

- **404 Not Found**: Occurs when a specified member or resource (e.g., favorite) does not exist. Confirm the ID or parameters are correct and that the resource has not been deleted. Use the search endpoint to verify existence before other operations.

- **General Authentication Errors**: If endpoints return authentication-related errors, ensure the user is logged in and the session is valid. Refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting login and token issues.

Always inspect the response body for detailed error messages, which provide clues for resolution.

## Tips and Tricks
To make the most of the Members API, consider the following best practices:

- Use the search endpoint with specific filters to efficiently retrieve members without fetching all data.
- When updating members, only include fields that need to change to minimize data transfer and reduce error risks.
- Handle profile picture uploads and deletions carefully, as they involve file operations; ensure the file is in an acceptable format to avoid bad request errors.
- For managed member features, understand the role-based restrictions to avoid unnecessary 403 errors.
- Test endpoints with optional parameters to understand default behaviors, such as how missing filters in search return all members.
- Cache member responses when possible to improve performance, especially for frequently accessed data like the current user's details.