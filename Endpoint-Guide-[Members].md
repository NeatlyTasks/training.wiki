## Table of Contents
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
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Members endpoint allows users to manage their personal accounts, including creating, updating, and deleting member profiles, as well as handling favorites and profile pictures. This functionality supports user registration, profile customization, and personalized features within the Neatly application, enhancing user experience and data organization.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Member
- **Description**: This endpoint is used to register a new member in the system. It handles the creation of a new user account with the provided details.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: A JSON object is required. The example below includes all possible attributes based on the schema, with comments indicating required or optional status and constraints.
  ```jsonc
  {
    "first_name": "John",          // Required, string, minimum length of 1 character
    "username": "john_doe",        // Required, string, minimum length of 1 character, must be unique
    "password": "SecurePass123!",  // Required, string, must meet password policy (e.g., complexity requirements)
    "role": "adult",               // Optional, string, default is "adult", must be one of the predefined roles (e.g., "adult", "child")
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "email": "john@example.com",   // Optional, string, must be a valid email address
    "gender": "male",              // Optional, string, must be one of the predefined genders (e.g., "male", "female", "other")
    "age": 30                      // Optional, positive integer, typically between 0 and 120
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member created successfully          |
  | 400  | Bad Request   | Invalid input or username/email already exists |

### 2. Update Current Member
- **Description**: This endpoint allows a user to update their own member information, such as name, email, or password.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: A JSON object is optional, but if provided, it can include any of the attributes. All fields are optional based on the schema.
  ```jsonc
  {
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "john_doe_updated",// Optional, string, minimum length of 1 character, must be unique if provided
    "email": "john.new@example.com",// Optional, string, must be a valid email address and unique if provided
    "role": "adult",               // Optional, string, must be one of the predefined roles (e.g., "adult", "child")
    "password": "NewSecurePass!",  // Optional, string, must meet password policy if provided
    "gender": "male",              // Optional, string, must be one of the predefined genders (e.g., "male", "female", "other")
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean, indicates if the member account is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Member updated successfully          |
  | 400  | Bad Request   | Invalid input or username/email already exists |
  | 404  | Not Found     | Member not found                     |

### 3. Update Member by ID
- **Description**: This endpoint allows a user to update their own member information by specifying their ID. It ensures that only the user themselves can make changes.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: A JSON object is optional, but if provided, it can include any of the attributes. All fields are optional based on the schema.
  ```jsonc
  {
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "john_doe_updated",// Optional, string, minimum length of 1 character, must be unique if provided
    "email": "john.new@example.com",// Optional, string, must be a valid email address and unique if provided
    "role": "adult",               // Optional, string, must be one of the predefined roles (e.g., "adult", "child")
    "password": "NewSecurePass!",  // Optional, string, must meet password policy if provided
    "gender": "male",              // Optional, string, must be one of the predefined genders (e.g., "male", "female", "other")
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean, indicates if the member account is active
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Member updated successfully          |
  | 400  | Bad Request   | Invalid input or username/email already exists |
  | 403  | Forbidden     | Not authorized to update this member |
  | 404  | Not Found     | Member not found                     |

### 4. Delete Current Member
- **Description**: This endpoint enables a user to delete their own account permanently.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed, as the endpoint operates on the authenticated user's account.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member deleted successfully          |
  | 404  | Not Found     | Member not found                     |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the currently authenticated user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed, as the endpoint uses the authenticated user's session.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Member details retrieved successfully|
  | 404  | Not Found     | Member not found                     |

### 6. Search Members
- **Description**: This endpoint allows searching for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search/
  ```
- **Request Body Example**: A JSON object is optional. If provided, it can include any of the search attributes. All fields are optional based on the schema.
  ```jsonc
  {
    "id": 123,                     // Optional, positive integer, filters by member ID
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "john_doe",        // Optional, string, minimum length of 1 character
    "email": "john@example.com",   // Optional, string, must be a valid email address
    "role": "adult",               // Optional, string, must be one of the predefined roles (e.g., "adult", "child")
    "gender": "male",              // Optional, string, must be one of the predefined genders (e.g., "male", "female", "other")
    "age": 30,                     // Optional, positive integer
    "active": true                 // Optional, boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Members found and returned           |
  | 404  | Not Found     | No members match the search criteria |

### 7. Add Favorite
- **Description**: This endpoint allows a user to add a favorite entity, such as a task or project, associated with their account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites/
  ```
- **Request Body Example**: A JSON object is required, containing the entity details to favorite.
  ```jsonc
  {
    "favoritable_type": "task",    // Required, string, specifies the type of entity (e.g., "task", "project")
    "favoritable_id": 456          // Required, integer, specifies the ID of the entity
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Favorite added successfully          |
  | 400  | Bad Request   | Favorite already exists              |

### 8. Delete Favorite
- **Description**: This endpoint allows a user to remove a previously added favorite entity based on its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites/
  ```
- **Request Body Example**: No request body is needed. Instead, use query parameters to specify the favorite details. For example, append `?favoritable_type=task&favoritable_id=456` to the URL.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Favorite deleted successfully        |
  | 404  | Not Found     | Favorite not found                   |

### 9. Upload Profile Picture
- **Description**: This endpoint allows a user to upload or update their profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: No JSON body is used. Instead, send a multipart/form-data request with a file. The file should be included in a field named "file".
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Profile picture uploaded successfully|
  | 400  | Bad Request   | Invalid file or no file provided     |

### 10. Delete Profile Picture
- **Description**: This endpoint allows a user to delete their existing profile picture.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed, as the endpoint operates on the authenticated user's profile.
- **HTTP Responses**:
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Profile picture deleted successfully |
  | 400  | Bad Request   | No profile picture exists to delete  |

## Error Handling
Common errors when using the Members endpoint include authentication failures, invalid input, and resource not found issues. For example:
- **400 Bad Request**: This often occurs due to invalid data, such as duplicate usernames or emails, or failing password constraints. To troubleshoot, verify that all input fields meet the specified constraints and that the data is unique where required.
- **403 Forbidden**: This indicates a lack of authorization, such as attempting to update another user's details. Ensure you are using the correct endpoint (e.g., /me for self-updates) and that you are authenticated.
- **404 Not Found**: This happens when a resource, like a member or favorite, does not exist. Check that the provided IDs or search criteria are correct and that the resource has not been deleted.
- **401 Unauthorized**: Typically related to authentication issues; refer to the [Security Guide](Endpoint-Guide-[Security]) for steps to ensure proper login and token handling.

Always review the response body for detailed error messages, which provide specific reasons for failures. Testing endpoints with tools like Postman or curl can help identify issues early.

## Tips and Tricks
- When creating or updating members, provide only the necessary fields to minimize errors and improve efficiency.
- Use the search endpoint with specific filters to retrieve targeted results, which can be more efficient than fetching all members.
- For profile picture uploads, ensure the file is in a supported format (e.g., JPEG, PNG) to avoid upload failures.
- Handle favorite operations carefully by verifying entity types and IDs before adding or deleting to prevent unnecessary errors.
- Consider implementing retry logic for operations that may fail due to network issues, but always check for idempotent behavior in endpoints like updates and deletes.