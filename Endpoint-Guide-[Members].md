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
This section summarizes key changes to the Members API based on the last three commits that affected relevant files. Changes are listed in reverse chronological order, focusing on impacts to API usage.

- **August 24, 2025**:
  - Added "active_household_id" field to the member update and search request schemas. **Breaking Change:** Clients must update their code to handle this new optional field when sending update or search requests.
  - Added "active_household_id" to member response schemas. **Breaking Change:** Responses now include this optional field, requiring clients to account for it in parsing.

- **August 8, 2025**:
  - Changed the "profile_picture_url" field in member responses to use a string type instead of a URL object for improved compatibility.

- **August 3, 2025**:
  - **Breaking Change:** Modified endpoint paths to include trailing slashes (e.g., /me/ instead of /me). Clients need to update all API calls to use the new path formats to avoid 404 errors.

## Overview
The Members endpoint manages user accounts and profiles within the Neatly application, enabling features such as account creation, updates, and management of favorites and relationships like managed members and managers. This supports personalized experiences and secure user interactions.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for the Members API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Member
- **Description**: Registers a new member account with the provided details. This is typically used for user sign-up.
- **Authentication**: No authentication required.
- **HTTP Method and Path**:
  ```http
  POST /members
  ```
- **Request Body**: A JSON object based on the MemberCreate schema. All attributes are included with examples, indicating if they are required or optional and any constraints.
  ```jsonc
  {
    "first_name": "John",               // Required: String, minimum length 1
    "username": "john_doe",             // Required: String, minimum length 3, alphanumeric with underscores
    "password": "SecureP@ssw0rd",       // Required: String, minimum length 8
    "last_name": "Doe",                 // Optional: String, minimum length 1
    "email": "john.doe@example.com",    // Optional: Valid email address
    "gender": "male",                   // Optional: Enum value, either "male" or "female"
    "age": 30,                          // Optional: Integer, between 0 and 120 inclusive
    "pin": "1234"                       // Optional: String, typically for PIN codes
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Member created successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |

### 2. Update Current Member
- **Description**: Updates the details of the currently authenticated member's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/me
  ```
- **Request Body**: A JSON object based on the MemberUpdate schema. All fields are optional, with examples and constraints provided.
  ```jsonc
  {
    "first_name": "John",               // Optional: String, minimum length 1
    "last_name": "Doe",                 // Optional: String, minimum length 1
    "username": "john_doe_updated",     // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.doe.updated@example.com", // Optional: Valid email address
    "password": "NewSecureP@ssw0rd",    // Optional: String, minimum length 8
    "gender": "male",                   // Optional: Enum value, either "male" or "female"
    "age": 31,                          // Optional: Integer, between 0 and 120 inclusive
    "active": true,                     // Optional: Boolean, indicates if the member is active
    "pin": "5678",                      // Optional: String, for PIN codes
    "active_household_id": 123          // Optional: Positive integer, ID of the active household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized to perform the update. |

### 3. Update Member by ID
- **Description**: Updates a specific member's details by their ID, with authorization checks to ensure the user can modify the member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  PUT /members/{member_id}
  ```
- **Request Body**: Same as Update Current Member, based on MemberUpdate schema.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member updated successfully. |
  | 400  | Bad Request   | Invalid input or duplicate username/email. |
  | 404  | Not Found     | Member not found. |
  | 403  | Forbidden     | Not authorized to update this member. |

### 4. Delete Current Member
- **Description**: Deletes the account of the currently authenticated member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me
  ```
- **Request Body**: No request body is needed as this operation does not require additional data.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member deleted successfully. |
  | 404  | Not Found     | Member not found. |

### 5. Get Current Member
- **Description**: Retrieves the details of the currently authenticated member's profile.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me
  ```
- **Request Body**: No request body is needed as this is a GET request.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Member details returned successfully. |
  | 404  | Not Found     | Member not found. |

### 6. Search Members
- **Description**: Searches for members based on provided filters or returns all members if no filters are specified.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/search
  ```
- **Request Body**: A JSON object based on the MemberSearch schema. All fields are optional for flexible filtering.
  ```jsonc
  {
    "id": 123,                          // Optional: Positive integer, member ID
    "first_name": "John",               // Optional: String, minimum length 1
    "last_name": "Doe",                 // Optional: String, minimum length 1
    "username": "john_doe",             // Optional: String, minimum length 3, alphanumeric with underscores
    "email": "john.doe@example.com",    // Optional: Valid email address
    "role": "adult",                    // Optional: Enum value, either "child" or "adult"
    "gender": "male",                   // Optional: Enum value, either "male" or "female"
    "age": 30,                          // Optional: Integer, between 0 and 120 inclusive
    "active": true,                     // Optional: Boolean, indicates if the member is active
    "active_household_id": 123          // Optional: Positive integer, ID of the active household
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of matching members returned. |
  | 404  | Not Found     | No member found for the specified ID filter. |
  | 400  | Bad Request   | Invalid input in search criteria. |

### 7. Add Favorite
- **Description**: Adds a favorite entity (e.g., a task or project) for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/favorites
  ```
- **Request Body**: A JSON object based on the FavoriteCreate schema.
  ```jsonc
  {
    "favoritable_type": "task",         // Required: String, type of the entity (e.g., "task", "project")
    "favoritable_id": 123               // Required: Positive integer, ID of the entity
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Favorite added successfully. |
  | 400  | Bad Request   | Favorite already exists or invalid input. |

### 8. Delete Favorite
- **Description**: Removes a favorite entity for the current user based on its type and ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/favorites
  ```
- **Request Body**: No request body is needed. Use query parameters for `favoritable_type` and `favoritable_id`.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Favorite deleted successfully. |
  | 404  | Not Found     | Favorite not found. |
  | 400  | Bad Request   | Invalid input in query parameters. |

### 9. Upload Profile Picture
- **Description**: Uploads or updates the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/me/profile-picture
  ```
- **Request Body**: Expects multipart/form-data with a file. Use the MemberImageUpload schema, which includes a file field.
  - Note: The request should include a file upload, not JSON. The schema defines a file attribute for the profile picture.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture uploaded and member updated. |
  | 400  | Bad Request   | Invalid file or no profile picture to update. |

### 10. Delete Profile Picture
- **Description**: Deletes the profile picture for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /members/me/profile-picture
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Profile picture deleted and member updated. |
  | 400  | Bad Request   | No profile picture exists to delete. |

### 11. Create Managed Member
- **Description**: Creates a new managed member (e.g., for child accounts) and assigns the current user as a manager.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/managed-members
  ```
- **Request Body**: A JSON object based on the ManagedMemberCreate schema.
  ```jsonc
  {
    "first_name": "ChildName",          // Required: String, minimum length 1
    "last_name": "LastName",            // Optional: String, minimum length 1
    "gender": "female",                 // Optional: Enum value, either "male" or "female"
    "age": 10                           // Optional: Integer, between 0 and 120 inclusive
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Managed member created successfully. |
  | 400  | Bad Request   | Invalid input or email already exists. |
  | 403  | Forbidden     | Not authorized to create managed members (e.g., user not an adult). |

### 12. Get Managed Members for Current User
- **Description**: Retrieves a list of managed members for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |

### 13. Get Managed Members by ID
- **Description**: Retrieves a list of managed members for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managed-members
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managed members returned. |
  | 404  | Not Found     | Specified member not found. |
  | 403  | Forbidden     | Not authorized to view this member's managed members. |

### 14. Get Managers for Current User
- **Description**: Retrieves a list of managers for the current user.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/me/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |

### 15. Get Managers by ID
- **Description**: Retrieves a list of managers for a specified member ID, with authorization checks.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  GET /members/{member_id}/managers
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of managers returned. |
  | 404  | Not Found     | Specified member not found. |
  | 403  | Forbidden     | Not authorized to view this member's managers. |

### 16. Add Manager to Member
- **Description**: Assigns a new manager to a specified managed member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /members/{member_id}/managers/{manager_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Manager assigned successfully. |
  | 404  | Not Found     | Member or manager not found. |
  | 403  | Forbidden     | Not authorized to manage this member. |
  | 400  | Bad Request   | Manager already assigned or invalid input. |

## Error Handling
Common errors when using the Members API include:
- **400 Bad Request**: Occurs due to invalid input, such as missing required fields, invalid data types, or duplicates (e.g., username or email already exists). Ensure all request data conforms to the schema constraints and check for uniqueness before submitting.
- **403 Forbidden**: Happens when the user lacks permission, such as attempting to update or view another member's data without authorization. Verify user roles and relationships (e.g., manager status) before making requests.
- **404 Not Found**: Returned if the specified member or resource does not exist. Confirm IDs are correct and resources are available in the system.
- **401 Unauthorized**: May occur if authentication is required but not provided or invalid. Always ensure the user is logged in and using a valid session.
Troubleshoot by reviewing request payloads, authentication status, and API responses for detailed error messages.

## Tips and Tricks
- Use the search endpoint for flexible querying of members by various attributes, which can help in retrieving specific user data efficiently.
- When updating member details, only include fields that need to change to minimize data transfer and avoid unnecessary errors.
- Handle profile picture uploads as multipart/form-data requests, ensuring file types are appropriate to prevent failures.
- For endpoints involving managed members or managers, understand the authorization rules to avoid common 403 errors.
- Test endpoints with optional fields to ensure compatibility with different user scenarios.