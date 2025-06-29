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
The Members endpoint in the Neatly backend API enables users to manage their personal accounts and related features. This includes creating new members, updating account details, searching for members, managing favorites, and handling profile pictures. By using this endpoint, users can maintain accurate and secure user data, which supports features like personalized experiences and data retrieval within the Neatly application.

For details on authentication, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members API. Each endpoint requires authentication to ensure secure access. Endpoints are listed in a logical order based on common usage.

### 1. Create Member
- **Description**: This endpoint is used to register a new member account with the required details. It is suitable for scenarios where a new user needs to be added to the system.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body Example**: The request body must be in JSON format. All required fields must be provided, and optional fields can be included as needed. Below is an example with comments indicating requirements and constraints:
  ```jsonc
  {
    "first_name": "John",          // Required, string, minimum length of 1 character
    "username": "johndoe",         // Required, string, minimum length of 1 character, must be unique
    "password": "securepassword",  // Required, string
    "role": "adult",               // Optional, string, default is "adult", must be one of the defined roles (e.g., "adult", "child")
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "email": "john@example.com",   // Optional, valid email address
    "gender": "male",              // Optional, string, must be one of the defined genders (e.g., "male", "female", "other")
    "age": 30                      // Optional, positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member was successfully created. |
  | 400  | Bad Request   | Username or email already exists, or invalid input provided. |

### 2. Update Current Member
- **Description**: This endpoint allows a user to update their own account information, such as name, email, or password. It provides a convenient way to modify personal details without specifying an ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body Example**: The request body is optional and should only include fields that need to be updated. Fields not provided will not be changed. Example with comments:
  ```jsonc
  {
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "johndoe_updated", // Optional, string, minimum length of 1 character, must be unique if provided
    "email": "john.updated@example.com", // Optional, valid email address, must be unique if provided
    "role": "adult",               // Optional, string, must be one of the defined roles (e.g., "adult", "child")
    "password": "newsecurepassword", // Optional, string
    "gender": "male",              // Optional, string, must be one of the defined genders (e.g., "male", "female", "other")
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Username or email already exists, or invalid input provided. |
  | 404  | Not Found     | Member not found. |

### 3. Update Member by ID
- **Description**: This endpoint allows a user to update their own account information by providing their member ID. It is similar to updating the current member but requires the ID in the path.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body Example**: Similar to updating the current member, only include fields that need to be changed. Example with comments:
  ```jsonc
  {
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "johndoe_updated", // Optional, string, minimum length of 1 character, must be unique if provided
    "email": "john.updated@example.com", // Optional, valid email address, must be unique if provided
    "role": "adult",               // Optional, string, must be one of the defined roles (e.g., "adult", "child")
    "password": "newsecurepassword", // Optional, string
    "gender": "male",              // Optional, string, must be one of the defined genders (e.g., "male", "female", "other")
    "age": 31,                     // Optional, positive integer
    "active": true                 // Optional, boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member was successfully updated. |
  | 400  | Bad Request   | Username or email already exists, or invalid input provided. |
  | 403  | Forbidden     | Not authorized to update this member (e.g., ID mismatch). |
  | 404  | Not Found     | Member not found. |

### 4. Delete Current Member
- **Description**: This endpoint enables a user to permanently delete their own account. Use this with caution as it removes all associated data.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body Example**: No request body is needed for this endpoint, as it operates on the authenticated user's account.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member was successfully deleted. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: This endpoint retrieves the details of the currently authenticated user, including profile information.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body Example**: No request body is needed, as this is a GET request that does not accept input data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details were successfully retrieved. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: This endpoint allows users to search for members based on various filters or return all members if no filters are provided. It supports flexible querying for member data.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search/
  ```
- **Request Body Example**: The request body is optional. If provided, it should contain search filters. Fields not included will not be applied. Example with comments:
  ```jsonc
  {
    "id": 123,                     // Optional, positive integer, searches for a specific member by ID
    "first_name": "John",          // Optional, string, minimum length of 1 character
    "last_name": "Doe",            // Optional, string, minimum length of 1 character
    "username": "johndoe",         // Optional, string, minimum length of 1 character
    "email": "john@example.com",   // Optional, valid email address
    "role": "adult",               // Optional, string, must be one of the defined roles (e.g., "adult", "child")
    "gender": "male",              // Optional, string, must be one of the defined genders (e.g., "male", "female", "other")
    "age": 30,                     // Optional, positive integer
    "active": true                 // Optional, boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Members matching the search criteria were successfully retrieved. |
  | 404  | Not Found     | No members found matching the criteria (e.g., specific ID not found). |

### 7. Add Favorite
- **Description**: This endpoint allows users to mark an entity, such as a task or project, as a favorite for quick access later.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites/
  ```
- **Request Body Example**: The request body must include the type and ID of the entity to favorite. Example with comments:
  ```jsonc
  {
    "favoritable_type": "task",    // Required, string, e.g., "task", "project"
    "favoritable_id": 456          // Required, integer, ID of the entity to favorite
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite was successfully added. |
  | 400  | Bad Request   | Favorite already exists for this entity. |

### 8. Delete Favorite
- **Description**: This endpoint removes a previously added favorite entity for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites/
  ```
- **Request Body Example**: No request body is needed. Instead, provide the entity type and ID as query parameters in the URL.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite was successfully deleted. |
  | 404  | Not Found     | Favorite not found for the specified entity. |

### 9. Upload Profile Picture
- **Description**: This endpoint allows users to upload or update their profile picture. The image is stored and associated with the user's account.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body Example**: The request should be sent as multipart/form-data, not JSON. Include a file field with the image. Example usage involves sending a file named "file".
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully uploaded or updated. |
  | 400  | Bad Request   | Invalid file or no file provided. |

### 10. Delete Profile Picture
- **Description**: This endpoint removes the user's profile picture, if one exists.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body Example**: No request body is needed for this endpoint.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture was successfully deleted. |
  | 400  | Bad Request   | No profile picture exists to delete. |

## Error Handling
When using the Members endpoint, common errors may occur due to authentication issues, invalid input, or resource not found. For authentication-related errors (e.g., 401 Unauthorized), refer to the [Security Guide](Endpoint-Guide-[Security]) for troubleshooting. Other frequent errors include:
- **400 Bad Request**: This often results from invalid data, such as duplicate usernames or emails, or missing required fields. To troubleshoot, verify that all input data meets the specified constraints and that unique fields are not already in use.
- **403 Forbidden**: Indicates a lack of permission, such as attempting to update another user's data. Ensure that you are only accessing your own resources.
- **404 Not Found**: Occurs when a resource, like a member or favorite, does not exist. Check that IDs and other identifiers are correct and current.
Always validate your requests using the provided schema examples and handle responses programmatically to display user-friendly error messages.

## Tips and Tricks
- **Use Appropriate HTTP Methods**: Stick to the specified methods (e.g., POST for creating, PUT for updating) to ensure compatibility and avoid errors.
- **Handle Optional Fields**: When updating members or searching, only include necessary fields in the request body to keep payloads efficient and reduce the risk of unintended changes.
- **Search Efficiently**: For the search endpoint, start with minimal filters to retrieve broad results, then refine with additional criteria to avoid unnecessary data transfer.
- **Manage Favorites**: Use the add and delete favorite endpoints to keep track of important entities; consider implementing client-side caching for frequently accessed favorites.
- **Profile Picture Management**: When uploading images, ensure files are in a supported format (e.g., JPEG, PNG) and within reasonable size limits to prevent upload failures.
- **Best Practices**: Always test endpoints with valid and invalid data to understand response behaviors, and use tools like API clients (e.g., curl or Postman) for easy experimentation.