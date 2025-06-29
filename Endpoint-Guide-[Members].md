## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Members API provides a set of endpoints to manage user accounts and related functionalities within the Neatly application. Whether you're creating a new account, updating your profile, or managing favorites, these endpoints allow you to interact with member data seamlessly. This guide is designed to help you understand and use the API effectively, regardless of your technical background.

## Endpoints

### 1. Create a New Member

- **Method and Path**: `POST /members/`
- **Authentication**: No authentication required.
- **Description**: This endpoint allows you to create a new member account in the Neatly application. Use this to register with your personal details.
- **Request Body Example**:
  ```jsonc
  {
    "username": "john_doe",        // Required: Unique username, 3-20 characters
    "email": "john@example.com",   // Required: Valid email address
    "password": "SecurePass123!",  // Required: Must meet password policy (e.g., min 8 characters)
    "first_name": "John",          // Required: First name
    "last_name": "Doe"             // Optional: Last name
  }
  ```
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 201  | Member created successfully         |
  | 400  | Invalid input or duplicate username/email |

### 2. Get Current Member Information

- **Method and Path**: `GET /members/me`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Retrieve the details of the currently logged-in member, such as username, email, and profile information.
- **Request Body**: No request body needed.
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Member details retrieved successfully |
  | 401  | Unauthorized (not logged in)         |
  | 404  | Member not found                     |

### 3. Update Current Member Information

- **Method and Path**: `PUT /members/me`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Update the personal information of the currently logged-in member, such as username, email, or password.
- **Request Body Example**:
  ```jsonc
  {
    "username": "john_doe_new",    // Optional: New unique username
    "email": "newjohn@example.com",// Optional: New email address
    "password": "NewPass123!",     // Optional: New password meeting policy
    "first_name": "John",          // Optional: Updated first name
    "last_name": "Doe"             // Optional: Updated last name
  }
  ```
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Member updated successfully         |
  | 400  | Invalid input or duplicate username/email |
  | 401  | Unauthorized (not logged in)         |
  | 404  | Member not found                     |

### 4. Update Member by ID

- **Method and Path**: `PUT /members/{member_id}`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Update the information of a specific member by their ID. Note that you can only update your own account.
- **Request Body Example**:
  ```jsonc
  {
    "username": "john_doe_new",    // Optional: New unique username
    "email": "newjohn@example.com",// Optional: New email address
    "password": "NewPass123!",     // Optional: New password meeting policy
    "first_name": "John",          // Optional: Updated first name
    "last_name": "Doe"             // Optional: Updated last name
  }
  ```
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Member updated successfully         |
  | 400  | Invalid input or duplicate username/email |
  | 401  | Unauthorized (not logged in)         |
  | 403  | Forbidden (not authorized to update this member) |
  | 404  | Member not found                     |

### 5. Delete Current Member Account

- **Method and Path**: `DELETE /members/me`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Permanently delete the account of the currently logged-in member. This action cannot be undone.
- **Request Body**: No request body needed.
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 204  | Member deleted successfully         |
  | 401  | Unauthorized (not logged in)         |
  | 404  | Member not found                     |

### 6. Search Members

- **Method and Path**: `POST /members/search/`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Search for members based on specific criteria like ID, username, or email. If no criteria are provided, all members are returned.
- **Request Body Example**:
  ```jsonc
  {
    "id": 1,                       // Optional: Search by member ID
    "username": "john_doe",        // Optional: Search by username
    "email": "john@example.com"    // Optional: Search by email
  }
  ```
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Members retrieved successfully      |
  | 401  | Unauthorized (not logged in)         |
  | 404  | Member not found (when searching by ID) |

### 7. Add a Favorite

- **Method and Path**: `POST /members/favorites/`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Mark an entity (e.g., a task or project) as a favorite for the currently logged-in member.
- **Request Body Example**:
  ```jsonc
  {
    "favoritable_type": "task",    // Required: Type of entity (e.g., 'task', 'project')
    "favoritable_id": 123          // Required: ID of the entity to favorite
  }
  ```
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 201  | Favorite added successfully         |
  | 400  | Favorite already exists             |
  | 401  | Unauthorized (not logged in)         |

### 8. Delete a Favorite

- **Method and Path**: `DELETE /members/favorites/?favoritable_type={type}&favoritable_id={id}`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Remove a previously marked favorite for the currently logged-in member by specifying the entity type and ID.
- **Request Body**: No request body needed.
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 204  | Favorite deleted successfully       |
  | 401  | Unauthorized (not logged in)         |
  | 404  | Favorite not found                   |

### 9. Upload Profile Picture

- **Method and Path**: `POST /members/me/profile-picture`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Upload or update a profile picture for the currently logged-in member.
- **Request Body**: Requires a file upload (multipart/form-data). No JSON body needed.
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Profile picture uploaded successfully |
  | 400  | Invalid file or upload error         |
  | 401  | Unauthorized (not logged in)         |

### 10. Delete Profile Picture

- **Method and Path**: `DELETE /members/me/profile-picture`
- **Authentication**: Requires the user to be logged in. See the authentication guide for details.
- **Description**: Remove the profile picture of the currently logged-in member.
- **Request Body**: No request body needed.
- **Response Codes**:
  | Code | Description                          |
  |------|--------------------------------------|
  | 200  | Profile picture deleted successfully |
  | 400  | No profile picture to delete         |
  | 401  | Unauthorized (not logged in)         |

## Error Handling

When using the Members API, you may encounter errors. Here are common issues and how to address them:

- **401 Unauthorized**: This occurs if you're not logged in or your session has expired. Ensure you're authenticated before making requests. Refer to the authentication guide for login instructions.
- **403 Forbidden**: This happens when you try to update or access data that doesn't belong to you. Ensure you're operating on your own account.
- **404 Not Found**: This indicates the requested resource (e.g., member or favorite) doesn't exist. Double-check IDs or search criteria.
- **400 Bad Request**: Often due to invalid input, such as duplicate usernames/emails or weak passwords. Review the error message for specifics and adjust your request.
- **General Troubleshooting**: If an error persists, ensure your request format matches the examples provided. Check for typos in URLs or data fields.

## Tips and Tricks

- **Keep Your Password Secure**: When creating or updating a password, ensure it meets the security requirements (e.g., minimum length, no reuse of personal info). Avoid using the same password across platforms.
- **Profile Picture Size**: For optimal results, upload profile pictures with a square aspect ratio (e.g., 1:1) and a reasonable file size (under 2MB) to avoid upload issues.
- **Search Efficiently**: When using the search endpoint, specify only the fields you need to narrow down results and improve response time.
- **Favorites for Quick Access**: Use the favorites feature to bookmark frequently accessed tasks or projects for easier navigation in the Neatly app.
- **Test with Small Updates**: When updating your profile, make small changes first to ensure the request format is correct before updating multiple fields at once.