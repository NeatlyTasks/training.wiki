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
The Households endpoint allows users to manage household data, including creation, updates, and member interactions. This feature helps organize shared resources and user access, making it easier to collaborate within groups. To use these endpoints, users must follow the authentication guide to ensure they are logged in where required.

## Endpoints

### 1. Create a Household
This endpoint creates a new household for the authenticated user.

**HTTP Method and Path**  
```http
POST /households
```

**Authentication**  
Requires the user to be logged in.

**Description**  
Creates a new household with a specified name and automatically adds the current user as a member.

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
This endpoint updates an existing household's details.

**HTTP Method and Path**  
```http
PUT /households
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Updates the name or active status of a household that the user is a member of.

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
This endpoint uploads or updates an image for a household.

**HTTP Method and Path**  
```http
POST /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Uploads an image file for the household, replacing any existing image.

**Request Body Example**  
```jsonc
{
  "file": "example.jpg"  // Required; The image file to upload, such as a JPEG or PNG
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was successfully uploaded. |
| 400  | Bad Request   | The request contains invalid data.   |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 4. Delete Household Image
This endpoint deletes the image associated with a household.

**HTTP Method and Path**  
```http
DELETE /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Removes the current image from the household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was successfully deleted.  |
| 400  | Bad Request   | No image exists to delete.           |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 5. Delete a Household
This endpoint deletes an existing household.

**HTTP Method and Path**  
```http
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
Deletes a household if the user is a member.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The household was successfully deleted. |
| 400  | Bad Request   | An error occurred during deletion.   |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The household does not exist.        |

### 6. Search Households
This endpoint searches for households that the user is a member of.

**HTTP Method and Path**  
```http
POST /households/search/
```

**Authentication**  
Requires the user to be logged in.

**Description**  
Searches households based on filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{
  "id": 123,               // Optional; The ID of the household to search for
  "name": "Search Name",   // Optional; The name of the household to search for
  "active": true           // Optional; Whether the household is active
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The search returned matching households. |
| 400  | Bad Request   | The request contains invalid data.   |
| 401  | Unauthorized  | The user is not authenticated.       |
| 404  | Not Found     | No households match the search criteria. |

### 7. Join a Household
This endpoint allows a user to join a household.

**HTTP Method and Path**  
```http
POST /households/join/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
Adds the current user to the specified household.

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
This endpoint adds a member to a household.

**HTTP Method and Path**  
```http
POST /households/members/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Adds a specified member or the current user to the household.

**Request Body Example**  
```jsonc
{
  "member_id": 456  // Optional; The ID of the member to add; if omitted, adds the current user
}
```

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The member was successfully added.   |
| 400  | Bad Request   | The member is already in the household. |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The member or household does not exist. |

### 9. Leave Household
This endpoint allows a user to leave a household.

**HTTP Method and Path**  
```http
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Removes the current user from the household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The user was successfully removed.   |
| 400  | Bad Request   | An error occurred during removal.    |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not in the household.    |
| 404  | Not Found     | The household does not exist.        |

### 10. Remove Member from Household
This endpoint removes a member from a household.

**HTTP Method and Path**  
```http
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
Removes a specified member from the household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The member was successfully removed. |
| 400  | Bad Request   | The member is not in the household.  |
| 401  | Unauthorized  | The user is not authenticated.       |
| 403  | Forbidden     | The user is not authorized for this household. |
| 404  | Not Found     | The member or household does not exist. |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized if not logged in), authorization issues (e.g., 403 Forbidden if not a household member), and data validation errors (e.g., 400 Bad Request for invalid input). To troubleshoot, verify your authentication status first, ensure all required fields are provided in the request body, and check that the household ID or member ID exists. Review response details for specific error messages and adjust your request accordingly.

## Tips and Tricks
- Always test endpoints in a development environment before production to avoid unintended changes.
- Use descriptive names for households to make searches more effective.
- If encountering frequent authentication errors, confirm that your session is active and refresh it as needed.
- Minimize the data in request bodies by only including required or changed attributes to improve efficiency.
- Combine searches with other endpoints, such as joining a household immediately after searching, to streamline workflows.