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
  - [9. Leave Household](#9-leave-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data in the Neatly backend API. This includes creating, updating, and deleting households, as well as managing members and images. It provides benefits such as organized group management and personalized access, making it easier to handle shared resources. For authentication, users must be logged in as described in the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households.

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
  "name": "Family Home"  // Required; The unique name of the household
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The household was successfully created. |
| 400  | Bad Request   | The request contains invalid data, such as a duplicate name. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user lacks permission.           |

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
  "name": "Updated Home Name",  // Optional; The new unique name of the household
  "active": true                // Optional; Whether the household is active
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The household was successfully updated. |
| 400  | Bad Request   | The request contains invalid data, such as a duplicate name. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 3. Upload Household Image
**HTTP Method and Path**  
```http
POST /households/image
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint uploads or updates an image for a household that the user is a member of.

**Request Body Example**  
```jsonc
{
  "file": "household_image.jpg"  // Required; The image file to upload
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was successfully uploaded or updated. |
| 400  | Bad Request   | The request contains invalid data.   |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 4. Delete Household Image
**HTTP Method and Path**  
```http
DELETE /households/image
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint deletes the image associated with a household that the user is a member of.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was successfully deleted.  |
| 400  | Bad Request   | No image exists for the household.   |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 5. Delete a Household
**HTTP Method and Path**  
```http
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint deletes a specified household if the user is a member.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The household was successfully deleted. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 6. Search Households
**HTTP Method and Path**  
```http
POST /households/search
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint searches for households that the user is a member of, using optional filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{
  "id": 1,                  // Optional; The ID of the household to search for
  "name": "Family Home",    // Optional; The name of the household to search for
  "active": true            // Optional; The active status to filter by
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The search returned matching households. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 404  | Not Found     | No households match the search criteria. |

### 7. Join a Household
**HTTP Method and Path**  
```http
POST /households/join/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint allows a user to join a specified household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The user was successfully added to the household. |
| 400  | Bad Request   | The user is already in the household. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 404  | Not Found     | The household does not exist.        |

### 8. Add Member to Household
**HTTP Method and Path**  
```http
POST /households/members
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint adds a member to a household that the user is part of, either by specifying a member ID or using the current user.

**Request Body Example**  
```jsonc
{
  "member_id": 123  // Optional; The ID of the member to add; if omitted, adds the current user
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The member was successfully added.   |
| 400  | Bad Request   | The member is already in the household. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household or member does not exist. |

### 9. Leave Household
**HTTP Method and Path**  
```http
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint allows a user to remove themselves from a household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The user was successfully removed from the household. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 10. Remove Member from Household
**HTTP Method and Path**  
```http
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes a specified member from a household that the user is part of.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The member was successfully removed. |
| 400  | Bad Request   | The member is not in the household.  |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household or member does not exist. |

## Error Handling
Common errors when using the Households endpoint include authentication issues (e.g., 401 Unauthorized if not logged in), authorization problems (e.g., 403 Forbidden if not a household member), and data validation errors (e.g., 400 Bad Request for invalid input like duplicate names). To troubleshoot, verify your authentication status first, ensure you are a member of the relevant household, and double-check request data for required fields and constraints. If errors persist, review the response details for specific messages and refer to the authentication guide for login procedures.

## Tips and Tricks
- Always include required fields in request bodies to avoid 400 errors.
- Use the search endpoint to verify household details before performing actions like updates or deletions.
- If frequently managing households, consider scripting requests for efficiency, but test them in a non-production environment first.
- Keep household names unique to prevent conflicts and ensure smooth operations.
- Monitor response codes closely to quickly identify and resolve issues related to permissions or data integrity.