This guide provides detailed instructions for using the **Member** endpoints of the Neatly backend API. These endpoints allow users to manage their account, search for members, and handle favorites for entities like tasks or projects. All endpoints require authentication unless otherwise noted.

## Base URL
The base URL for all member-related endpoints is `/members`.

## Authentication
Most endpoints require a valid JWT token obtained via the authentication process (see [Authentication Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)). Include the token in the `Authorization` header as `Bearer <token>`.

## Endpoints

### 1. Create a New Member
- **Endpoint**: `POST /members/`
- **Description**: Register a new member account with a username, email, and password.
- **Request Body**:
  ```jsonc
  {
    "first_name": "string", // Required
    "username": "string",   // Required
    "email": "string",      // Required
    "password": "string",   // Required
    "last_name": "string",  // Optional
    "gender": "string",     // Optional, must be "Male" or "Female"
    "age": 0,               // Optional, integer
    "role": "string"        // Optional, must be "Child" or "Adult", defaults to "Adult"
  }
  ```
- **Response**: Returns the created member's details (excluding the password).
  ```jsonc
  {
    "id": 1,
    "first_name": "string",
    "username": "string",
    "email": "string",
    "last_name": "string",
    "gender": "string",
    "age": 0,
    "role": "string",
    "datetime_created": "2025-06-21T15:53:00Z",
    "datetime_modified": "2025-06-21T15:53:00Z"
  }
  ```
- **Status Codes**:
  - `201 Created`: Member created successfully.
  - `400 Bad Request`: Username or email already exists.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/members/" \
  -H "Content-Type: application/json" \
  -d '{"first_name": "John", "username": "john_doe", "email": "john@example.com", "password": "securepassword123", "last_name": "Doe", "gender": "Male", "age": 30, "role": "Adult"}'
  ```

### 2. Update a Member by ID
- **Endpoint**: `PUT /members/{member_id}`
- **Description**: Update the details of a specific member. Only the authenticated user can update their own account.
- **Request Parameters**:
  - `member_id` (path, integer): The ID of the member to update.
- **Request Body**:
  ```jsonc
  {
    "first_name": "string", // Optional
    "username": "string",   // Optional
    "email": "string",      // Optional
    "password": "string",   // Optional
    "last_name": "string",  // Optional
    "gender": "string",     // Optional, must be "Male" or "Female"
    "age": 0,               // Optional, integer
    "role": "string"        // Optional, must be "Child" or "Adult"
  }
  ```
- **Response**: Updated member details.
  ```jsonc
  {
    "id": 1,
    "first_name": "string",
    "username": "string",
    "email": "string",
    "last_name": "string",
    "gender": "string",
    "age": 0,
    "role": "string",
    "datetime_created": "2025-06-21T15:53:00Z",
    "datetime_modified": "2025-06-21T16:00:00Z"
  }
  ```
- **Status Codes**:
  - `200 OK`: Member updated successfully.
  - `400 Bad Request`: Username or email already exists.
  - `403 Forbidden`: Not authorized to update this member.
  - `404 Not Found`: Member not found.
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/members/1" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"username": "new_john_doe", "first_name": "John", "email": "new_email@example.com", "last_name": "Doe", "gender": "Male", "age": 31, "role": "Adult"}'
  ```

### 3. Update Current Member
- **Endpoint**: `PUT /members/me`
- **Description**: Update the authenticated user's own details without specifying a member ID.
- **Request Body**:
  ```jsonc
  {
    "first_name": "string", // Optional
    "username": "string",   // Optional
    "email": "string",      // Optional
    "password": "string",   // Optional
    "last_name": "string",  // Optional
    "gender": "string",     // Optional, must be "Male" or "Female"
    "age": 0,               // Optional, integer
    "role": "string"        // Optional, must be "Child" or "Adult"
  }
  ```
- **Response**: Updated member details (same as above).
- **Status Codes**:
  - `200 OK`: Member updated successfully.
  - `400 Bad Request`: Username or email already exists.
  - `404 Not Found`: Member not found (unlikely).
- **Example**:
  ```bash
  curl -X PUT "https://api.neatly.app/members/me" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"email": "new_email@example.com", "first_name": "John", "last_name": "Doe", "gender": "Male", "age": 31, "role": "Adult"}'
  ```

### 4. Delete Current Member
- **Endpoint**: `DELETE /members/me`
- **Description**: Permanently delete the authenticated user's account.
- **Request Body**: None
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Account deleted successfully.
  - `404 Not Found`: Member not found (unlikely).
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/members/me" \
  -H "Authorization: Bearer <token>"
  ```

### 5. Get Current Member
- **Endpoint**: `GET /members/me`
- **Description**: Retrieve the authenticated user's details.
- **Request Body**: None
- **Response**: Member details.
  ```jsonc
  {
    "id": 1,
    "first_name": "string",
    "username": "string",
    "email": "string",
    "last_name": "string",
    "gender": "string",
    "age": 0,
    "role "string",
    "datetime_created": "2025-06-21T15:53:00Z",
    "datetime_modified": "2025-06-21T15:53:00Z"
  }
  ```
- **Status Codes**:
  - `200 OK`: Member details retrieved.
  - `404 Not Found`: Member not found (unlikely).
- **Example**:
  ```bash
  curl -X GET "https://api.neatly.app/members/me" \
  -H "Authorization: Bearer <token>"
  ```

### 6. Search Members
- **Endpoint**: `POST /members/search/`
- **Description**: Search for members by ID, username, or email. If no filters are provided, returns all members.
- **Request Body** (optional):
  ```jsonc
  {
    "id": 1,               // Optional, integer
    "username": "string",  // Optional
    "email": "string"      // Optional
  }
  ```
- **Response**: List of matching members.
  ```jsonc
  [
    {
      "id": 1,
      "first_name": "string",
      "username": "string",
      "email": "string",
      "last_name": "string",
      "gender": "string",
      "age": 0,
      "role": "string",
      "datetime_created": "2025-06-21T15:53:00Z",
      "datetime_modified": "2025-06-21T15:53:00Z"
    }
  ]
  ```
- **Status Codes**:
  - `200 OK`: Members retrieved successfully.
  - `404 Not Found`: Member not found (when searching by ID).
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/members/search/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"username": "john_doe"}'
  ```

### 7. Add a Favorite
- **Endpoint**: `POST /members/favorites/`
- **Description**: Mark an entity (e.g., task or project) as a favorite for the authenticated user.
- **Request Body**:
  ```jsonc
  {
    "favoritable_type": "string", // Required, e.g., "task", "project"
    "favoritable_id": 1           // Required, integer
  }
  ```
- **Response**: Created favorite details.
  ```jsonc
  {
    "id": 1,
    "member_id": 1,
    "favoritable_type": "task",
    "favoritable_id": 1
  }
  ```
- **Status Codes**:
  - `201 Created`: Favorite added successfully.
  - `400 Bad Request`: Favorite already exists.
- **Example**:
  ```bash
  curl -X POST "https://api.neatly.app/members/favorites/" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"favoritable_type": "task", "favoritable_id": 1}'
  ```

### 8. Remove a Favorite
- **Endpoint**: `DELETE /members/favorites/`
- **Description**: Remove a favorite entity for the authenticated user.
- **Query Parameters**:
  - `favoritable_type` (string, required): Type of the entity (e.g., "task", "project").
  - `favoritable_id` (integer, required): ID of the entity.
- **Request Body**: None
- **Response**: No content.
- **Status Codes**:
  - `204 No Content`: Favorite removed successfully.
  - `404 Not Found`: Favorite not found.
- **Example**:
  ```bash
  curl -X DELETE "https://api.neatly.app/members/favorites/?favoritable_type=task&favoritable_id=1" \
  -H "Authorization: Bearer <token>"
  ```

## Error Codes Summary
| Status Code | Description |
|-------------|-------------|
| `200 OK` | Request successful. |
| `201 Created` | Resource created successfully (e.g., new member or favorite). |
| `204 No Content` | Resource deleted successfully. |
| `400 Bad Request` | Invalid request (e.g., duplicate username/email or existing favorite). |
| `403 Forbidden` | User not authorized to perform the action. |
| `404 Not Found` | Resource (e.g., member or favorite) not found. |

## Notes
- Always include the `Authorization` header with a valid JWT token for authenticated endpoints.
- The `datetime_created` and `datetime_modified` fields in responses are in UTC (ISO 8601 format).
- For further details on authentication or other endpoints, refer to the respective API guides.

For questions or support, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app).