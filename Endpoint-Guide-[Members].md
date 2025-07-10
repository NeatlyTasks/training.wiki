## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Member](#1-create-member)
  - [2. Update Current Member](#2-update-current-member)
  - [3. Update Member](#3-update-member)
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

## Overview
The Members endpoint provides functionality for managing user accounts and related features in the Neatly backend API. This includes creating and updating member profiles, handling favorites, managing profile pictures, and supporting relationships such as managed members and managers. These capabilities help users maintain personalized accounts, track preferences, and organize family or group structures efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Member
- **Description**: This endpoint is used to register a new member in the Neatly application. It supports creating user accounts with essential details.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: The request body must be in JSON format. All required fields must be provided, and optional fields can be included as needed.
  ```jsonc
  {
    "first_name": "John",         // Required, string
    "username": "john_doe",       // Required, string with minimum length of 3 and only alphanumeric characters
    "password": "SecurePass123",  // Required, string with minimum length of 8
    "last_name": "Doe",           // Optional, string
    "email": "john@example.com",  // Optional, valid email address
    "gender": "male",             // Optional, one of the predefined gender values (e.g., "male", "female", "other")
    "age": 30,                    // Optional, integer between 0 and 120
    "pin": "1234"                 // Optional, string for a PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Member was successfully created. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: This endpoint allows the authenticated user to update their own member information, such as personal details or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: The request body is optional and can include any fields to update. Only provided fields are applied.
  ```jsonc
  {
    "first_name": "John",         // Optional, string
    "last_name": "Doe",           // Optional, string
    "username": "john_doe_updated", // Optional, string with minimum length of 3 and only alphanumeric characters
    "email": "john.updated@example.com", // Optional, valid email address
    "password": "NewSecurePass456", // Optional, string with minimum length of 8
    "gender": "male",             // Optional, one of the predefined gender values (e.g., "male", "female", "other")
    "age": 31,                    // Optional, integer between 0 and 120
    "active": true,               // Optional, boolean indicating if the member is active
    "pin": "5678"                 // Optional, string for a PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member was successfully updated. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 404  | Not Found         | Member not found. |

### 3. Update Member
- **Description**: This endpoint allows updating a specific member's information by ID, with authorization checks to ensure only the member or their managers can make changes.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, only provided fields are applied.
  ```jsonc
  {
    "first_name": "John",         // Optional, string
    "last_name": "Doe",           // Optional, string
    "username": "john_doe_updated", // Optional, string with minimum length of 3 and only alphanumeric characters
    "email": "john.updated@example.com", // Optional, valid email address
    "password": "NewSecurePass456", // Optional, string with minimum length of 8
    "gender": "male",             // Optional, one of the predefined gender values (e.g., "male", "female", "other")
    "age": 31,                    // Optional, integer between 0 and 120
    "active": true,               // Optional, boolean indicating if the member is active
    "pin": "5678"                 // Optional, string for a PIN code
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member was successfully updated. |
  | 400  | Bad Request       | Invalid input or duplicate username/email. |
  | 403  | Forbidden         | Not authorized to update this member. |
  | 404  | Not Found         | Member not found. |

### 4. Delete Current Member
- **Description**: This endpoint enables the authenticated user to delete their own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed as this endpoint does not require any input data.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Member was successfully deleted. |
  | 404  | Not Found         | Member not found. |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the authenticated user, including profile information.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed as this endpoint retrieves data based on the authenticated user.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Member details were successfully retrieved. |
  | 404  | Not Found         | Member not found. |

### 6. Search Members
- **Description**: This endpoint allows searching for members based on various filters or returns all members if no filters are provided.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body Example**: All fields are optional, allowing flexible filtering. If no fields are provided, all members are returned.
  ```jsonc
  {
    "id": 1,                      // Optional, positive integer for member ID
    "first_name": "John",         // Optional, string
    "last_name": "Doe",           // Optional, string
    "username": "john_doe",       // Optional, string with minimum length of 3 and only alphanumeric characters
    "email": "john@example.com",  // Optional, valid email address
    "role": "adult",              // Optional, one of the predefined role values (e.g., "adult", "child")
    "gender": "male",             // Optional, one of the predefined gender values (e.g., "male", "female", "other")
    "age": 30,                    // Optional, integer between 0 and 120
    "active": true                // Optional, boolean indicating if the member is active
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of matching members was successfully retrieved. |
  | 404  | Not Found         | No member found for the specified ID. |

### 7. Add Favorite
- **Description**: This endpoint allows the authenticated user to add a favorite entity, such as a task or project.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example**: The request body must specify the type and ID of the entity to favorite.
  ```jsonc
  {
    "favoritable_type": "task",   // Required, string indicating the type of entity (e.g., "task", "project")
    "favoritable_id": 123         // Required, integer ID of the entity
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Favorite was successfully added. |
  | 400  | Bad Request       | Favorite already exists. |

### 8. Delete Favorite
- **Description**: This endpoint allows the authenticated user to remove a favorite entity by specifying its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body Example**: No request body is needed as the endpoint uses query parameters for the favoritable type and ID.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Favorite was successfully deleted. |
  | 404  | Not Found         | Favorite not found. |

### 9. Upload Profile Picture
- **Description**: This endpoint allows the authenticated user to upload or update their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: No JSON request body is used. Instead, send a multipart/form-data request with a file field named "file" containing the image.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture was successfully uploaded or updated. |

### 10. Delete Profile Picture
- **Description**: This endpoint allows the authenticated user to delete their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed as this endpoint operates on the current user's data.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | Profile picture was successfully deleted. |
  | 400  | Bad Request       | No profile picture exists to delete. |

### 11. Create Managed Member
- **Description**: This endpoint allows an authenticated user (with appropriate role) to create a managed member, such as a child account, and assign themselves as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: The request body includes basic details for the managed member.
  ```jsonc
  {
    "first_name": "Child",        // Required, string
    "last_name": "User",          // Optional, string
    "gender": "other",            // Optional, one of the predefined gender values (e.g., "male", "female", "other")
    "age": 10                     // Optional, integer between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | Managed member was successfully created. |
  | 400  | Bad Request       | Invalid input or email already exists. |
  | 403  | Forbidden         | Not authorized to create managed members (e.g., role restriction). |

### 12. Get Managed Members for Current User
- **Description**: This endpoint retrieves a list of managed members for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body Example**: No request body is needed as this endpoint retrieves data based on the authenticated user.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members was successfully retrieved. |

### 13. Get Managed Members by Member ID
- **Description**: This endpoint retrieves a list of managed members for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body Example**: No request body is needed as the member ID is part of the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managed members was successfully retrieved. |
  | 403  | Forbidden         | Not authorized to view this member's managed members. |
  | 404  | Not Found         | Member not found. |

### 14. Get Managers for Current User
- **Description**: This endpoint retrieves a list of managers for the authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body Example**: No request body is needed as this endpoint retrieves data based on the authenticated user.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers was successfully retrieved. |

### 15. Get Managers by Member ID
- **Description**: This endpoint retrieves a list of managers for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body Example**: No request body is needed as the member ID is part of the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | List of managers was successfully retrieved. |
  | 403  | Forbidden         | Not authorized to view this member's managers. |
  | 404  | Not Found         | Member not found. |

### 16. Add Manager to Member
- **Description**: This endpoint allows assigning a new manager to a managed member, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body Example**: No request body is needed as the member ID and manager ID are part of the path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | Manager was successfully assigned. |
  | 400  | Bad Request       | Manager already assigned. |
  | 403  | Forbidden         | Not authorized to manage this member. |
  | 404  | Not Found         | Member or manager not found. |

## Error Handling
- **400 Bad Request**: Occurs when input data is invalid or conflicts exist (e.g., duplicate username or email). Ensure all required fields are provided and data meets constraints, such as minimum lengths or valid formats.
- **403 Forbidden**: Happens when the user lacks permission (e.g., not authorized to update or view certain members). Verify user roles and relationships, and confirm access rights.
- **404 Not Found**: Triggered when a resource (e.g., member or favorite) does not exist. Check that IDs and parameters are correct and current.
- **General Troubleshooting**: Always ensure proper authentication; review API responses for detailed error messages; test with minimal data to isolate issues.

## Tips and Tricks
- Use the search endpoint with specific filters to efficiently retrieve targeted member data without fetching all records.
- When updating member information, only include fields that need to change to avoid unnecessary updates.
- For file uploads like profile pictures, ensure the content type is set to multipart/form-data and use appropriate file formats (e.g., JPEG, PNG).
- Handle password updates carefully by adhering to minimum length and complexity requirements to maintain security.
- Leverage the no-content responses (204 status) for delete operations to confirm successful actions without additional data.