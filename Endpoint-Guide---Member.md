# Members Endpoint Guide

Welcome to the **Members Endpoint Guide** for the Neatly backend API! This guide is designed to help you interact with the Members-related endpoints of our service. Whether you're registering a new member, updating your profile, managing favorites, or uploading a profile picture, this document provides all the details you need to use the API effectively. Let's dive in!

## Overview

The Members API allows you to manage user accounts and related functionalities in the Neatly application. All endpoints require authentication unless explicitly stated otherwise. Ensure you include a valid `Authorization` header with a Bearer token for protected routes.

**Base URL**: `/members`

## Authentication

Most endpoints require a valid JWT token for authentication. Include it in the `Authorization` header as follows:

```
Authorization: Bearer <your-token>
```

## Endpoints

### 1. Create a New Member

- **Endpoint**: `POST /members/`
- **Description**: Register a new member in the Neatly application.
- **Status Code**: `201 Created` on success
- **Request Payload**:
  - `username` (required): Unique username for the member.
  - `email` (required): Unique email address for the member.
  - `password` (required): Password for the account (must meet security requirements).
  - `first_name` (required): Member's first name.
  - `last_name` (optional): Member's last name.
- **Example Request**:
  ```jsonc
  {
      "username": "johndoe",
      "email": "john.doe@example.com",
      "password": "SecurePass123!",
      "first_name": "John",
      "last_name": "Doe"
  }
  ```
- **Response Payload**:
  - `id`: Unique identifier for the member.
  - `username`: Member's username.
  - `email`: Member's email.
  - `first_name`: Member's first name.
  - `last_name`: Member's last name (if provided).
  - `profile_picture_url`: URL to the member's profile picture (null if not set).
  - `created_at`: Timestamp when the member was created.
  - `updated_at`: Timestamp when the member was last updated.
- **Example Response**:
  ```jsonc
  {
      "id": 1,
      "username": "johndoe",
      "email": "john.doe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "profile_picture_url": null,
      "created_at": "2023-10-01T12:00:00Z",
      "updated_at": "2023-10-01T12:00:00Z"
  }
  ```
- **Error Codes**:
  - `400 Bad Request`: Username or email already exists, or password does not meet security requirements.

### 2. Update Current Member

- **Endpoint**: `PUT /members/me`
- **Description**: Update the authenticated member's information.
- **Status Code**: `200 OK` on success
- **Request Payload**:
  - `username` (optional): New username (must be unique).
  - `email` (optional): New email (must be unique).
  - `password` (optional): New password (must meet security requirements).
  - `first_name` (optional): New first name.
  - `last_name` (optional): New last name.
- **Example Request**:
  ```jsonc
  {
      "username": "johnnydoe",
      "email": "johnny.doe@example.com"
  }
  ```
- **Response Payload**: Same as the `Create a New Member` response.
- **Error Codes**:
  - `400 Bad Request`: Username or email already exists, or password does not meet security requirements.
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `404 Not Found`: Member not found (unlikely for current user).

### 3. Update Member by ID

- **Endpoint**: `PUT /members/{member_id}`
- **Description**: Update a member's information by their ID (only accessible by the member themselves).
- **Status Code**: `200 OK` on success
- **Request Payload**: Same as `Update Current Member`.
- **Response Payload**: Same as `Create a New Member` response.
- **Error Codes**:
  - `400 Bad Request`: Username or email already exists, or password does not meet security requirements.
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `403 Forbidden`: Not authorized to update this member (ID does not match current user).
  - `404 Not Found`: Member not found.

### 4. Delete Current Member

- **Endpoint**: `DELETE /members/me`
- **Description**: Delete the authenticated member's account permanently.
- **Status Code**: `204 No Content` on success
- **Request Payload**: None
- **Response Payload**: None
- **Error Codes**:
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `404 Not Found`: Member not found (unlikely for current user).

### 5. Get Current Member

- **Endpoint**: `GET /members/me`
- **Description**: Retrieve the authenticated member's information.
- **Status Code**: `200 OK` on success
- **Request Payload**: None
- **Response Payload**: Same as `Create a New Member` response.
- **Error Codes**:
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `404 Not Found`: Member not found (unlikely for current user).

### 6. Search Members

- **Endpoint**: `POST /members/search/`
- **Description**: Search for members based on filters or retrieve all members if no filters are provided.
- **Status Code**: `200 OK` on success
- **Request Payload**:
  - `id` (optional): Member ID to search for a specific member.
  - `username` (optional): Username to filter by.
  - `email` (optional): Email to filter by.
- **Example Request**:
  ```jsonc
  {
      "username": "johndoe"
  }
  ```
- **Response Payload**: Array of member objects, same structure as `Create a New Member` response.
- **Example Response**:
  ```jsonc
  [
      {
          "id": 1,
          "username": "johndoe",
          "email": "john.doe@example.com",
          "first_name": "John",
          "last_name": "Doe",
          "profile_picture_url": null,
          "created_at": "2023-10-01T12:00:00Z",
          "updated_at": "2023-10-01T12:00:00Z"
      }
  ]
  ```
- **Error Codes**:
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `404 Not Found`: Member not found (when searching by ID).

### 7. Add Favorite

- **Endpoint**: `POST /members/favorites/`
- **Description**: Mark an entity (e.g., task or project) as a favorite for the current member.
- **Status Code**: `201 Created` on success
- **Request Payload**:
  - `favoritable_type` (required): Type of entity (e.g., "task", "project").
  - `favoritable_id` (required): ID of the entity to favorite.
- **Example Request**:
  ```jsonc
  {
      "favoritable_type": "task",
      "favoritable_id": 123
  }
  ```
- **Response Payload**:
  - `id`: Unique identifier for the favorite.
  - `member_id`: ID of the member who favorited the entity.
  - `favoritable_type`: Type of the favorited entity.
  - `favoritable_id`: ID of the favorited entity.
  - `created_at`: Timestamp when the favorite was created.
- **Error Codes**:
  - `400 Bad Request`: Favorite already exists for this entity.
  - `401 Unauthorized`: Invalid or missing authentication token.

### 8. Delete Favorite

- **Endpoint**: `DELETE /members/favorites/`
- **Description**: Remove a favorite entity for the current member.
- **Status Code**: `204 No Content` on success
- **Query Parameters**:
  - `favoritable_type` (required): Type of entity (e.g., "task", "project").
  - `favoritable_id` (required): ID of the entity to unfavorite.
- **Request Payload**: None
- **Response Payload**: None
- **Error Codes**:
  - `401 Unauthorized`: Invalid or missing authentication token.
  - `404 Not Found`: Favorite not found for the specified entity.

### 9. Upload Profile Picture

- **Endpoint**: `POST /members/me/profile-picture`
- **Description**: Upload or update the current member's profile picture.
- **Status Code**: `200 OK` on success
- **Request Payload**: Form data with a file upload.
  - `file` (required): Image file to upload (supported formats: JPEG, PNG, etc.).
- **Response Payload**: Same as `Create a New Member` response, with updated `profile_picture_url`.
- **Error Codes**:
  - `400 Bad Request`: Invalid file format or upload error.
  - `401 Unauthorized`: Invalid or missing authentication token.

### 10. Delete Profile Picture

- **Endpoint**: `DELETE /members/me/profile-picture`
- **Description**: Delete the current member's profile picture.
- **Status Code**: `200 OK` on success
- **Request Payload**: None
- **Response Payload**: Same as `Create a New Member` response, with `profile_picture_url` set to `null`.
- **Error Codes**:
  - `400 Bad Request`: No profile picture to delete.
  - `401 Unauthorized`: Invalid or missing authentication token.

## General Error Handling

All endpoints may return the following generic error codes in addition to endpoint-specific errors:

- `401 Unauthorized`: Missing or invalid authentication token.
- `500 Internal Server Error`: Unexpected server-side issue. Please contact support if this persists.

## Tips for Usage

- Always validate input data before sending requests to avoid `400 Bad Request` errors.
- Ensure your authentication token is valid and included in the `Authorization` header for protected endpoints.
- When uploading profile pictures, ensure the file size and format are supported to avoid upload errors.

If you have any questions or need further assistance, feel free to reach out to our support team. Happy coding with Neatly! 🚀