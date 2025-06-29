## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Household](#1-create-a-household)
  - [2. Update a Household](#2-update-a-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete a Household](#5-delete-a-household)
  - [6. Search Households](#6-search-households)
  - [7. Join a Household](#7-join-a-household)
  - [8. Add Member to Household](#8-add-member-to-household)
  - [9. Leave a Household](#9-leave-a-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data in the Neatly backend API. This includes creating, updating, and deleting households, as well as managing members and images. Using this endpoint helps organize shared resources efficiently among users, promoting collaboration and data organization. Note that all endpoints require authentication; refer to the authentication guide for details on how to log in.

## Endpoints

### 1. Create a Household
**HTTP Method and Path**  
```http
POST /households
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint creates a new household with a specified name. The user creating the household is automatically added as a member.

**Request Body Example**  
```jsonc
{
  // Required: The name of the household (must be unique)
  "name": "Family Home"  // Example: A string with at least 1 character
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Household successfully created. |
| 400  | Bad Request   | Household name already exists. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not authorized.         |

### 2. Update a Household
**HTTP Method and Path**  
```http
PUT /households
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint updates an existing household's details, such as its name or active status, for households the user is a member of.

**Request Body Example**  
```jsonc
{
  // Optional: The new name of the household (must be unique if provided)
  "name": "Updated Home",  // Example: A string with at least 1 character
  // Optional: Whether the household is active
  "active": true           // Example: A boolean value
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household successfully updated. |
| 400  | Bad Request   | New name already exists or invalid data. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not a member of the household. |
| 404  | Not Found     | Household not found.         |

### 3. Upload Household Image
**HTTP Method and Path**  
```http
POST /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint uploads or updates an image for a household. The user must be a member of the household to perform this action.

**Request Body Example**  
No request body is needed; the image is sent as a file upload.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully uploaded or updated. |
| 400  | Bad Request   | Invalid file or data.        |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not a member of the household. |
| 404  | Not Found     | Household not found.         |

### 4. Delete Household Image
**HTTP Method and Path**  
```http
DELETE /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes the image associated with a household. The user must be a member of the household.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully deleted.  |
| 400  | Bad Request   | No image exists for the household. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not a member of the household. |
| 404  | Not Found     | Household not found.         |

### 5. Delete a Household
**HTTP Method and Path**  
```http
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint deletes a specified household. The user must be a member of the household to proceed.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Household successfully deleted. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not a member of the household. |
| 404  | Not Found     | Household not found.         |

### 6. Search Households
**HTTP Method and Path**  
```http
POST /households/search/
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint searches for households that the user is a member of, using filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{
  // Optional: The ID of the household to search for
  "id": 123,               // Example: An integer value
  // Optional: The name of the household
  "name": "Family",        // Example: A string with at least 1 character
  // Optional: Whether the household is active
  "active": true           // Example: A boolean value
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | List of matching households returned. |
| 401  | Unauthorized  | Authentication failed.       |
| 404  | Not Found     | Searched household not found. |

### 7. Join a Household
**HTTP Method and Path**  
```http
POST /households/join/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint allows a user to join a specified household by its ID.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | User successfully joined the household. |
| 400  | Bad Request   | User is already in the household. |
| 401  | Unauthorized  | Authentication failed.       |
| 404  | Not Found     | Household not found.         |

### 8. Add Member to Household
**HTTP Method and Path**  
```http
POST /households/members/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint adds a member to a household, either the current user or another specified member.

**Request Body Example**  
```jsonc
{
  // Optional: The ID of the member to add
  "member_id": 456         // Example: An integer value representing the member's ID
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Member successfully added.   |
| 400  | Bad Request   | Member is already in the household. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not authorized.         |
| 404  | Not Found     | Household or member not found. |

### 9. Leave a Household
**HTTP Method and Path**  
```http
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint allows a user to remove themselves from a household.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | User successfully left the household. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not a member of the household. |
| 404  | Not Found     | Household or user not found. |

### 10. Remove Member from Household
**HTTP Method and Path**  
```http
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes a specified member from a household. The user performing the action must be a member of the household.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Member successfully removed. |
| 400  | Bad Request   | Member not in the household. |
| 401  | Unauthorized  | Authentication failed.       |
| 403  | Forbidden     | User not authorized.         |
| 404  | Not Found     | Household or member not found. |

## Error Handling
Common errors when using the Households endpoints include authentication issues, such as receiving a 401 Unauthorized if not logged in, or a 403 Forbidden if not a member of the household. For 400 Bad Request errors, check that required fields like household names are unique and correctly formatted. If a 404 Not Found occurs, verify that the household or member ID exists. To troubleshoot, review the response details for specific messages, ensure your request matches the endpoint requirements, and confirm your authentication status before retrying.

## Tips and Tricks
- Always test endpoints in a development environment first to avoid unintended changes.
- Use unique and descriptive names for households to prevent conflicts.
- When searching or joining households, provide filters to narrow results and improve efficiency.
- Handle image uploads carefully by ensuring files are in a supported format to avoid errors.
- Monitor response codes closely; a 2xx code indicates success, while 4xx codes often point to client-side issues like invalid input.