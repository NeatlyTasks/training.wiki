## Overview

Welcome to the Members Endpoint Guide for the Neatly backend API. This guide is designed to help you interact with the endpoints related to member management, including creating, updating, and deleting member accounts, searching for members, managing favorites, and handling profile pictures. Whether you're building a frontend application or integrating with Neatly, this document provides all the necessary details to use these endpoints effectively. For authentication requirements, refer to the Authentication Guide if needed.

## Endpoints

### 1. Create a New Member

- **URL**: `/members/`
- **Method**: `POST`
- **Authentication**: None required
- **Description**: Register a new member in the Neatly application with basic details like username, email, and password.

**Request Example**:
```jsonc
{
  "username": "john_doe",        // Required: Unique identifier for the member
  "email": "john@example.com",   // Required: Unique email address for the member
  "password": "SecurePass123!",  // Required: Must meet password strength criteria
  "first_name": "John",          // Required: Member's first name
  "last_name": "Doe"             // Optional: Member's last name
}
```

**Possible Responses**:
- `201 Created`: Member successfully created.
- `400 Bad Request`: Username or email already exists, or password does not meet strength requirements.

### 2. Update Current Member's Information

- **URL**: `/members/me`
- **Method**: `PUT`
- **Authentication**: Member must be logged in
- **Description**: Update the personal information of the currently logged-in member, such as username, email, or password.

**Request Example**:
```jsonc
{
  "username": "john_doe_new",    // Optional: New unique username
  "email": "john.new@example.com", // Optional: New unique email address
  "password": "NewSecurePass123!", // Optional: New password, must meet strength criteria
  "first_name": "Johnny",        // Optional: Updated first name
  "last_name": "Doe"             // Optional: Updated last name
}
```

**Possible Responses**:
- `200 OK`: Member information updated successfully.
- `400 Bad Request`: Username or email already exists, or password does not meet strength requirements.
- `404 Not Found`: Member not found (unlikely for current user).

### 3. Update Member by ID

- **URL**: `/members/{member_id}`
- **Method**: `PUT`
- **Authentication**: Member must be logged in
- **Description**: Update the information of a specific member by their ID. Only the member themselves can update their details.

**Request Example**:
```jsonc
{
  "username": "john_doe_new",    // Optional: New unique username
  "email": "john.new@example.com", // Optional: New unique email address
  "password": "NewSecurePass123!", // Optional: New password, must meet strength criteria
  "first_name": "Johnny",        // Optional: Updated first name
  "last_name": "Doe"             // Optional: Updated last name
}
```

**Possible Responses**:
- `200 OK`: Member information updated successfully.
- `400 Bad Request`: Username or email already exists, or password does not meet strength requirements.
- `403 Forbidden`: Not authorized to update this member (ID does not match current user).
- `404 Not Found`: Member with the specified ID not found.

### 4. Delete Current Member

- **URL**: `/members/me`
- **Method**: `DELETE`
- **Authentication**: Member must be logged in
- **Description**: Permanently delete the account of the currently logged-in member.

**Request Example**: No body required.

**Possible Responses**:
- `204 No Content`: Member successfully deleted.
- `404 Not Found`: Member not found (unlikely for current user).

### 5. Get Current Member's Information

- **URL**: `/members/me`
- **Method**: `GET`
- **Authentication**: Member must be logged in
- **Description**: Retrieve the details of the currently logged-in member, including profile picture URL if available.

**Request Example**: No body required.

**Possible Responses**:
- `200 OK`: Member information retrieved successfully.
- `404 Not Found`: Member not found (unlikely for current user).

### 6. Search Members

- **URL**: `/members/search/`
- **Method**: `POST`
- **Authentication**: Member must be logged in
- **Description**: Search for members based on criteria like ID, username, or email. If no criteria are provided, all members are returned.

**Request Example**:
```jsonc
{
  "id": 1,                       // Optional: Search by specific member ID (returns single result)
  "username": "john_doe",        // Optional: Search by username
  "email": "john@example.com"    // Optional: Search by email
}
```

**Possible Responses**:
- `200 OK`: List of matching members returned (single member if searching by ID).
- `404 Not Found`: Member not found when searching by specific ID.

### 7. Add a Favorite

- **URL**: `/members/favorites/`
- **Method**: `POST`
- **Authentication**: Member must be logged in
- **Description**: Mark an entity (e.g., task or project) as a favorite for the current member.

**Request Example**:
```jsonc
{
  "favoritable_type": "task",    // Required: Type of entity (e.g., 'task', 'project')
  "favoritable_id": 123          // Required: ID of the entity to favorite
}
```

**Possible Responses**:
- `201 Created`: Favorite successfully added.
- `400 Bad Request`: Favorite already exists for the specified entity.

### 8. Delete a Favorite

- **URL**: `/members/favorites/`
- **Method**: `DELETE`
- **Authentication**: Member must be logged in
- **Description**: Remove a favorite entity for the current member based on its type and ID.

**Request Example**: No body required. Use query parameters:
- `favoritable_type`: Type of entity (e.g., 'task', 'project')
- `favoritable_id`: ID of the entity

**Possible Responses**:
- `204 No Content`: Favorite successfully deleted.
- `404 Not Found`: Favorite not found for the specified entity.

### 9. Upload Profile Picture

- **URL**: `/members/me/profile-picture`
- **Method**: `POST`
- **Authentication**: Member must be logged in
- **Description**: Upload or update the profile picture for the current member. Expects a file upload.

**Request Example**: Form data with a file field named `file`. No JSON body.

**Possible Responses**:
- `200 OK`: Profile picture uploaded successfully.
- `400 Bad Request`: Invalid file or upload error.

### 10. Delete Profile Picture

- **URL**: `/members/me/profile-picture`
- **Method**: `DELETE`
- **Authentication**: Member must be logged in
- **Description**: Remove the profile picture of the current member.

**Request Example**: No body required.

**Possible Responses**:
- `200 OK`: Profile picture deleted successfully.
- `400 Bad Request`: No profile picture exists to delete.

## Error Handling

When using the Members endpoints, you may encounter the following common HTTP error codes:
- `400 Bad Request`: Invalid input data, such as duplicate username/email, weak password, or malformed requests.
- `403 Forbidden`: Attempting to access or modify data without proper authorization (e.g., updating another member's details).
- `404 Not Found`: The requested resource (e.g., member or favorite) does not exist.
- `500 Internal Server Error`: Rare server-side issues. Contact support if this persists.

Always check the response body for detailed error messages to understand the cause of the issue. Ensure your requests adhere to the required formats and authentication rules to minimize errors.

## Tips and Tricks

- **Password Strength**: When creating or updating a password, ensure it meets Neatly's security requirements (e.g., minimum length, no reuse of personal info). The API will reject weak passwords with a detailed error.
- **Profile Pictures**: Use supported image formats (e.g., JPEG, PNG) for uploads to avoid errors. Keep file sizes reasonable for faster processing.
- **Searching Members**: Use specific filters like `id` for quick lookups or omit filters to retrieve all members. Combine filters like `username` and `email` for precise results.
- **Favorites Management**: Keep track of favorited entities in your application to prevent duplicate requests for adding favorites.
- **Error Debugging**: Log error messages from API responses to help troubleshoot issues during integration. Most errors include actionable details.
- **Rate Limiting**: Be mindful of request frequency to avoid potential rate limits, especially when searching or updating data in bulk.