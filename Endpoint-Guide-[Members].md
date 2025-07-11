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
This section summarizes the key changes to the Members API and related schemas based on the last 5 commits. Changes are presented in reverse chronological order by commit date, focusing on aspects that affect API usage. Only the date is provided in the format "MMMM dd, yyyy".

- **July 11, 2025**:
  - Minor updates to documentation in the API and schema files, including corrections to docstrings. No functional changes or updates to endpoints, schemas, or behaviors.
  - Minor updates to documentation in the API and schema files, including corrections to docstrings. No functional changes or updates to endpoints, schemas, or behaviors.
  - Minor updates to documentation in the API and schema files, including corrections to docstrings. No functional changes or updates to endpoints, schemas, or behaviors.
  - Minor updates to documentation in the API and schema files, including corrections to docstrings. No functional changes or updates to endpoints, schemas, or behaviors.
- **July 10, 2025**:
  - **Breaking Change:** Updated schemas for member creation and update with additional validation constraints, such as stricter patterns for usernames. This may require updates to request bodies in client applications to comply with new rules.
  - Added new endpoints for managing managed members, including creation and retrieval. Users can now utilize these endpoints for features like assigning managers.
  - Reorganized API code with section headers for better readability, but no changes to endpoint paths or behaviors.

## Overview
The Members endpoint provides tools for users to manage their personal profiles, favorites, and relationships within the Neatly application. It supports creating, updating, and deleting member accounts, as well as handling features like profile pictures and managed member hierarchies. This helps maintain accurate user data and fosters better organization in shared environments.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details each endpoint available in the Members API. Endpoints are listed in a logical order, with information on usage, authentication requirements, request examples, and possible responses.

### 1. Create Member
- **Description**: Register a new member account with required details like username and password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "first_name": "John",            // Required: String, minimum length 1
    "username": "john_doe",          // Required: String, minimum length 3, alphanumeric with underscores
    "password": "SecurePass123!",    // Required: String, minimum length 8
    "last_name": "Doe",              // Optional: String, minimum length 1
    "email": "john@example.com",     // Optional: Valid email address
    "gender": "male",                // Optional: String, one of "male", "female", "other", or null
    "age": 30,                       // Optional: Integer, between 0 and 120 inclusive
    "pin": "1234"                    // Optional: String for PIN, can be null
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: Update the details of the currently authenticated member's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "first_name": "John",            // Optional: String, minimum length 1
    "last_name": "Smith",            // Optional: String, minimum length 1
    "username": "john_smith",        // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.smith@example.com", // Optional: Valid email address
    "password": "NewSecurePass!",    // Optional: String, minimum length 8
    "gender": "male",                // Optional: String, one of "male", "female", "other", or null
    "age": 31,                       // Optional: Integer, between 0 and 120 inclusive
    "active": true,                  // Optional: Boolean, indicates if the member is active
    "pin": "5678"                    // Optional: String for PIN, can be null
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
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "first_name": "John",            // Optional: String, minimum length 1
    "last_name": "Smith",            // Optional: String, minimum length 1
    "username": "john_smith",        // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.smith@example.com", // Optional: Valid email address
    "password": "NewSecurePass!",    // Optional: String, minimum length 8
    "gender": "male",                // Optional: String, one of "male", "female", "other", or null
    "age": 31,                       // Optional: Integer, between 0 and 120 inclusive
    "active": true,                  // Optional: Boolean, indicates if the member is active
    "pin": "5678"                    // Optional: String for PIN, can be null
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
- **Request Body**: No request body is needed for this endpoint.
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
- **Request Body**: No request body is needed for this endpoint.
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
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "id": 123,                       // Optional: Integer, member ID
    "first_name": "John",            // Optional: String, minimum length 1
    "last_name": "Doe",              // Optional: String, minimum length 1
    "username": "john_doe",          // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john@example.com",     // Optional: Valid email address
    "role": "adult",                 // Optional: String, one of "adult", "child", etc.
    "gender": "male",                // Optional: String, one of "male", "female", "other", or null
    "age": 30,                       // Optional: Integer, between 0 and 120 inclusive
    "active": true                   // Optional: Boolean, indicates if the member is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 404  | Not Found     | No member found for the specified ID filter. |

### 7. Add Favorite
- **Description**: Add a favorite entity (e.g., task or project) for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "favoritable_type": "task",      // Required: String, type of entity (e.g., "task", "project")
    "favoritable_id": 456            // Required: Integer, ID of the entity
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully. |
  | 400  | Bad Request   | Favorite already exists. |

### 8. Delete Favorite
- **Description**: Remove a favorite entity for the current user by specifying its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed; use query parameters for `favoritable_type` and `favoritable_id`.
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
- **Request Body**: This endpoint uses multipart/form-data. Provide a file in the `file` field.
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
- **Request Body**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted and member updated. |
  | 400  | Bad Request   | No profile picture exists to delete. |

### 11. Create Managed Member
- **Description**: Create a new managed member (e.g., for child accounts) and assign the current user as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body Example** (JSON format, using jsonc for comments):
  ```jsonc
  {
    "first_name": "ChildName",       // Required: String, minimum length 1
    "last_name": "FamilyName",       // Optional: String, minimum length 1
    "gender": "other",               // Optional: String, one of "male", "female", "other", or null
    "age": 10                        // Optional: Integer, between 0 and 120 inclusive
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email already exists. |
  | 403  | Forbidden     | Not authorized (e.g., user not an adult). |

### 12. Get Managed Members for Current User
- **Description**: Retrieve a list of managed members for the current user.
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

### 13. Get Managed Members by Member ID
- **Description**: Retrieve managed members for a specified member ID, with authorization checks.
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
  | 403  | Forbidden     | Not authorized to view this member's managed members. |
  | 404  | Not Found     | Member not found. |

### 14. Get Managers for Current User
- **Description**: Retrieve a list of managers for the current user.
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

### 15. Get Managers by Member ID
- **Description**: Retrieve managers for a specified member ID, with authorization checks.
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
  | 403  | Forbidden     | Not authorized to view this member's managers. |
  | 404  | Not Found     | Member not found. |

### 16. Add Manager to Member
- **Description**: Assign a new manager to a specified managed member.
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
  | 400  | Bad Request   | Manager already assigned. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 404  | Not Found     | Member or manager not found. |

## Error Handling
Common errors when using the Members API include authentication issues, invalid input, and authorization failures. Here are some examples and troubleshooting steps:
- **400 Bad Request**: Occurs when input data violates schema constraints, such as duplicate usernames or emails. Ensure all required fields are provided and values meet the specified constraints (e.g., minimum length, valid email format). Check the response detail for specific error messages.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update another member's details without authorization. Verify that the authenticated user has the necessary role or relationship (e.g., manager status) and is part of the same household.
- **404 Not Found**: Returned when a member or favorite does not exist. Confirm that the ID or other identifiers are correct and that the resource has not been deleted.
- **General Troubleshooting**: Always include proper authentication headers. For endpoints with optional fields, test with minimal required data first. If errors persist, review the response body for detailed messages and ensure client requests align with the documented schemas.

## Tips and Tricks
- Always include authentication to access endpoints, as most require the user to be logged in. Refer to the Security Guide for setup.
- When updating members, use optional fields sparingly to avoid unnecessary changes; only send fields that need updating.
- For search operations, start with broad queries and refine filters to improve efficiency and reduce error rates.
- Handle file uploads (e.g., profile pictures) carefully, ensuring the file is in an accepted format and size to avoid 400 errors.
- Cache responses for read-only endpoints like getting member details to reduce API calls and improve performance.
- Test endpoints with sample data to understand constraints, such as username patterns, before integrating into applications.