## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Members API provides a set of endpoints to manage user accounts and related functionalities within the Neatly application. Whether you're creating a new account, updating your profile, or managing favorites, these endpoints allow you to interact with member data seamlessly. For details on how to authenticate and access these endpoints, please refer to the Authentication Guide.

## Endpoints

### 1. Create a New Member

- **Method and Path**: `POST /members/`
- **Authentication**: No authentication required.
- **Description**: Registers a new member in the Neatly application with details such as username, email, and password.

**Request Body Example**:
```jsonc
{
  "username": "john_doe",          // Required; must be unique
  "email": "john@example.com",     // Required; must be unique and valid
  "password": "SecurePass123!",    // Required; must meet security criteria
  "first_name": "John",            // Required
  "last_name": "Doe"               // Optional
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 201  | Created              | Member successfully created.            |
| 400  | Bad Request          | Invalid input or duplicate username/email. |

### 2. Get Current Member Information

- **Method and Path**: `GET /members/me`
- **Authentication**: Requires the user to be logged in.
- **Description**: Retrieves the details of the currently logged-in member, such as username and email.
- **Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Member details retrieved successfully.  |
| 404  | Not Found            | Member not found (unlikely for current user). |

### 3. Update Current Member Information

- **Method and Path**: `PUT /members/me`
- **Authentication**: Requires the user to be logged in.
- **Description**: Updates the information of the currently logged-in member, such as username or password.

**Request Body Example**:
```jsonc
{
  "username": "john_doe_new",      // Optional; must be unique if provided
  "email": "john.new@example.com", // Optional; must be unique if provided
  "password": "NewSecurePass123!", // Optional; must meet security criteria
  "first_name": "John",            // Optional
  "last_name": "Doe"               // Optional
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Member details updated successfully.    |
| 400  | Bad Request          | Invalid input or duplicate username/email. |
| 404  | Not Found            | Member not found (unlikely for current user). |

### 4. Update Member by ID

- **Method and Path**: `PUT /members/{member_id}`
- **Authentication**: Requires the user to be logged in.
- **Description**: Updates the information of a specific member by their ID. Only the logged-in user can update their own details.

**Request Body Example**:
```jsonc
{
  "username": "john_doe_new",      // Optional; must be unique if provided
  "email": "john.new@example.com", // Optional; must be unique if provided
  "password": "NewSecurePass123!", // Optional; must meet security criteria
  "first_name": "John",            // Optional
  "last_name": "Doe"               // Optional
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Member details updated successfully.    |
| 400  | Bad Request          | Invalid input or duplicate username/email. |
| 403  | Forbidden            | Not authorized to update this member.   |
| 404  | Not Found            | Member not found.                       |

### 5. Delete Current Member Account

- **Method and Path**: `DELETE /members/me`
- **Authentication**: Requires the user to be logged in.
- **Description**: Permanently deletes the account of the currently logged-in member.
- **Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 204  | No Content           | Member account deleted successfully.    |
| 404  | Not Found            | Member not found (unlikely for current user). |

### 6. Search Members

- **Method and Path**: `POST /members/search/`
- **Authentication**: Requires the user to be logged in.
- **Description**: Searches for members based on provided filters like ID or username. Returns all members if no filters are provided.

**Request Body Example**:
```jsonc
{
  "id": 1,                         // Optional; search by member ID
  "username": "john_doe",          // Optional; search by username
  "email": "john@example.com"      // Optional; search by email
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Matching members retrieved successfully. |
| 404  | Not Found            | Member not found (when searching by ID). |

### 7. Add a Favorite

- **Method and Path**: `POST /members/favorites/`
- **Authentication**: Requires the user to be logged in.
- **Description**: Allows the current user to mark an entity (e.g., a task or project) as a favorite.

**Request Body Example**:
```jsonc
{
  "favoritable_type": "task",      // Required; type of entity (e.g., 'task', 'project')
  "favoritable_id": 123            // Required; ID of the entity to favorite
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 201  | Created              | Favorite added successfully.            |
| 400  | Bad Request          | Favorite already exists for this entity. |

### 8. Delete a Favorite

- **Method and Path**: `DELETE /members/favorites/`
- **Authentication**: Requires the user to be logged in.
- **Description**: Removes a previously marked favorite for the current user based on entity type and ID.
- **Request Body**: No request body needed. Use query parameters `favoritable_type` and `favoritable_id`.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 204  | No Content           | Favorite deleted successfully.          |
| 404  | Not Found            | Favorite not found.                     |

### 9. Upload Profile Picture

- **Method and Path**: `POST /members/me/profile-picture`
- **Authentication**: Requires the user to be logged in.
- **Description**: Uploads or updates the profile picture for the current member.
- **Request Body**: Requires a file upload (multipart form data).

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Profile picture uploaded successfully.  |
| 400  | Bad Request          | Invalid file or upload error.           |

### 10. Delete Profile Picture

- **Method and Path**: `DELETE /members/me/profile-picture`
- **Authentication**: Requires the user to be logged in.
- **Description**: Deletes the profile picture of the current member.
- **Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Profile picture deleted successfully.   |
| 400  | Bad Request          | No profile picture to delete.           |

## Error Handling

When using the Members API, you may encounter the following common errors. Here's how to troubleshoot them:

- **400 Bad Request**: This often occurs due to invalid input, such as a duplicate username/email or a password that doesn't meet security requirements. Double-check your input data and ensure all required fields are provided correctly.
- **403 Forbidden**: This indicates you don't have permission to perform the action (e.g., updating another user's details). Ensure you're acting on your own account.
- **404 Not Found**: This happens when a requested resource (e.g., a member or favorite) doesn't exist. Verify the ID or criteria used in your request.
- **General Troubleshooting**: If an error persists, ensure you're logged in and using the correct endpoint. Review the response message for specific details about the issue.

## Tips and Tricks

- **Keep Your Profile Updated**: Regularly update your email and username to ensure they remain unique and relevant.
- **Password Security**: When setting or updating a password, use a strong combination of letters, numbers, and special characters to enhance security.
- **Favorites for Quick Access**: Use the favorites feature to quickly access frequently used tasks or projects.
- **Profile Picture Format**: When uploading a profile picture, use common image formats like JPEG or PNG for compatibility, and keep the file size reasonable to avoid upload issues.
- **Test with Small Updates**: If you're new to using APIs, start by making small updates (e.g., changing just the first name) to get comfortable with the request structure.