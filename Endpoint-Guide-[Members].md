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
This section summarizes key changes to the Members API based on the last three commits affecting the API and schema files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **August 8, 2025**:
  - Updated the way profile picture URLs are constructed in responses for endpoints like getting the current member and uploading a profile picture. This change simplifies URL handling but should not affect how users access or use the URLs.
- **August 3, 2025**:
  - **Breaking Change:** Added trailing slashes to several endpoint paths (e.g., /me/ instead of /me). This requires updates to any client code that makes requests to these endpoints to include the trailing slash, or requests may fail.
  - Minor updates to endpoint paths for consistency, such as adding slashes to managed members and managers endpoints.
- **July 11, 2025**:
  - Minor documentation improvements in endpoint descriptions and schemas, with no changes to functionality or behavior.

## Overview
The Members endpoint allows users to manage their profiles, favorites, and relationships within the Neatly application. It supports creating and updating user accounts, handling profile pictures, searching for members, and managing parent-child or manager-member relationships. This feature enhances user personalization and organization, making it easier to track activities and permissions.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Member
- **Description**: Register a new member account with basic details. This endpoint is typically used for user sign-up.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object with member details. The following example includes all possible attributes with comments indicating if they are required or optional.
  ```jsonc
  {
    "first_name": "John",      // Required: The member's first name (string, min length 1)
    "username": "john_doe",    // Required: Unique username (string, min length 3, alphanumeric and underscores only)
    "password": "SecurePass123", // Required: Password (string, min length 8)
    "last_name": "Doe",        // Optional: The member's last name (string, min length 1)
    "email": "john@example.com", // Optional: Email address (valid email format)
    "gender": "male",          // Optional: Gender (enum: "male" or "female")
    "age": 30,                 // Optional: Age (integer, between 0 and 120)
    "pin": "1234"              // Optional: PIN code (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated user's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object with optional fields to update. Only provided fields are applied.
  ```jsonc
  {
    "first_name": "Jane",      // Optional: The member's first name (string, min length 1)
    "last_name": "Smith",      // Optional: The member's last name (string, min length 1)
    "username": "jane_smith",  // Optional: Unique username (string, min length 3, alphanumeric and underscores only)
    "email": "jane@example.com", // Optional: Email address (valid email format)
    "password": "NewSecurePass", // Optional: New password (string, min length 8)
    "gender": "female",        // Optional: Gender (enum: "male" or "female")
    "age": 28,                 // Optional: Age (integer, between 0 and 120)
    "active": true,            // Optional: Account status (boolean)
    "pin": "5678"              // Optional: PIN code (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized (e.g., for managed members). |

### 3. Update Member by ID
- **Description**: Update a specific member's details by their ID. Only the user themselves or authorized managers can perform this action.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, with optional fields.
  ```jsonc
  {
    "first_name": "Jane",      // Optional: The member's first name (string, min length 1)
    "last_name": "Smith",      // Optional: The member's last name (string, min length 1)
    "username": "jane_smith",  // Optional: Unique username (string, min length 3, alphanumeric and underscores only)
    "email": "jane@example.com", // Optional: Email address (valid email format)
    "password": "NewSecurePass", // Optional: New password (string, min length 8)
    "gender": "female",        // Optional: Gender (enum: "male" or "female")
    "age": 28,                 // Optional: Age (integer, between 0 and 120)
    "active": true,            // Optional: Account status (boolean)
    "pin": "5678"              // Optional: PIN code (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized to update this member. |

### 4. Delete Current Member
- **Description**: Delete the account of the currently authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member deleted successfully. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: Retrieve the details of the currently authenticated user's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned. |
  | 404  | Not Found     | Member not found. |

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
    "id": 123,                 // Optional: Member ID (positive integer)
    "first_name": "John",      // Optional: First name (string, min length 1)
    "last_name": "Doe",        // Optional: Last name (string, min length 1)
    "username": "john_doe",    // Optional: Username (string, min length 3, alphanumeric and underscores only)
    "email": "john@example.com", // Optional: Email address (valid email format)
    "role": "adult",           // Optional: Role (enum: "child" or "adult")
    "gender": "male",          // Optional: Gender (enum: "male" or "female")
    "age": 30,                 // Optional: Age (integer, between 0 and 120)
    "active": true             // Optional: Account status (boolean)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 404  | Not Found     | No member found for the specified ID. |
  | 400  | Bad Request   | Invalid search parameters. |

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
    "favoritable_type": "task", // Required: Type of the entity (string, e.g., "task", "project")
    "favoritable_id": 456       // Required: ID of the entity (integer)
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
- **Request Body Example**: No request body is needed. Use query parameters for the entity type and ID.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully. |
  | 404  | Not Found     | Favorite not found. |

### 9. Upload Profile Picture
- **Description**: Upload or update the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: Expects multipart/form-data with a file. In JSON terms for illustration, but use form data in practice.
  ```jsonc
  {
    "file": "profile.jpg"      // Required: The profile picture file (uploaded as multipart/form-data)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded and member updated. |
  | 400  | Bad Request   | Invalid file or no file provided. |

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
  | 200  | OK            | Profile picture deleted and member updated. |
  | 400  | Bad Request   | No profile picture exists to delete. |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., a child account) and assign the current user as a manager. Restricted to users with appropriate roles.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example**: A JSON object with managed member details.
  ```jsonc
  {
    "first_name": "ChildName", // Required: The managed member's first name (string, min length 1)
    "last_name": "LastName",   // Optional: The managed member's last name (string, min length 1)
    "gender": "male",          // Optional: Gender (enum: "male" or "female")
    "age": 10                  // Optional: Age (integer, between 0 and 120)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email already exists. |
  | 403  | Forbidden     | Not authorized (e.g., user not an adult). |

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
  | 200  | OK            | List of managed members returned. |

### 13. Get Managed Members by Member ID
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
  | 200  | OK            | List of managed members returned. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized to view this member's managed members. |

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
  | 200  | OK            | List of managers returned. |

### 15. Get Managers by Member ID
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
  | 200  | OK            | List of managers returned. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized to view this member's managers. |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint; use path parameters for member ID and manager ID.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully. |
  | 404  | Not Found     | Member or manager not found. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 400  | Bad Request   | Manager already assigned. |

## Error Handling
When using the Members API, common errors may occur due to invalid input, authentication issues, or resource conflicts. Here are some troubleshooting steps:
- **400 Bad Request**: Check for invalid data in the request body, such as missing required fields or duplicates (e.g., username or email already exists). Validate input against the schema before sending requests.
- **403 Forbidden**: Ensure the user is logged in and has the necessary permissions, such as being an adult for creating managed members or being authorized to update specific members.
- **404 Not Found**: Verify that the member ID or favorite exists. Use the search endpoint to confirm resource availability before performing actions.
- **401 Unauthorized**: Refer to the [Security Guide](Endpoint-Guide-[Security]) for authentication setup. Ensure tokens are valid and not expired.
- If errors persist, review API responses for detailed messages and adjust requests accordingly.

## Tips and Tricks
- Always include authentication for endpoints requiring login to avoid unnecessary errors. Test with the [Security Guide](Endpoint-Guide-[Security]) for token management.
- When searching members, start with minimal filters for broader results, then refine to specific criteria for efficiency.
- For profile picture uploads, ensure files are in a compatible format (e.g., JPEG, PNG) and within size limits to prevent failures.
- Use the update endpoints sparingly; consider batching changes if multiple fields need updating in a single request where possible.
- Monitor for breaking changes in the Recent Changes section to keep client applications up-to-date.