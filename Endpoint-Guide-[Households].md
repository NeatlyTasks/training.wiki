## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Join Household](#7-join-household)
  - [8. Add Member to Household](#8-add-member-to-household)
  - [9. Leave Household](#9-leave-household)
  - [10. Remove Member from Household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data, such as creating, updating, and deleting households, as well as handling members and images. This endpoint helps organize shared resources and user access, making it easier to collaborate within groups. To use these endpoints, users must be authenticated as described in the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint includes the required HTTP method, authentication needs, a description, and relevant examples.

### 1. Create Household
**HTTP Method and Path**  
```csh
POST /households/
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
| 201  | Created       | Household successfully created |
| 400  | Bad Request   | Invalid input or name already exists |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Resource not found           |

### 2. Update Household
**HTTP Method and Path**  
```
PUT /households/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint updates an existing household's details, such as its name or active status, for households the user is a member of.

**Request Body Example**  
```jsonc
{
  // Optional: The new name for the household (must be unique if provided)
  "name": "Updated Home",  // Example: A string; only update if changing
  // Optional: Whether the household is active
  "active": true           // Example: A boolean value
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household successfully updated |
| 400  | Bad Request   | Invalid input or name conflict |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 3. Upload Household Image
**HTTP Method and Path**  
```
POST /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint uploads or updates an image for a household, replacing any existing image.

**Request Body Example**  
```jsonc
{
  // Required: The image file to upload (multipart/form-data)
  "file": "<file-content>"  // Example: An image file like JPEG or PNG
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully uploaded  |
| 400  | Bad Request   | Invalid file or input        |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 4. Delete Household Image
**HTTP Method and Path**  
```
DELETE /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes the image associated with a household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully deleted   |
| 400  | Bad Request   | No image exists to delete    |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 5. Delete Household
**HTTP Method and Path**  
```
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint deletes a specified household, provided the user is a member.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Household successfully deleted |
| 400  | Bad Request   | Invalid input                |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 6. Search Households
**HTTP Method and Path**  
```
POST /households/search/
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint searches for households that the user is a member of, based on filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{
  // Optional: The ID of the household to search for
  "id": 123,               // Example: An integer; returns a single result if provided
  // Optional: The name to match
  "name": "Family",        // Example: A string for partial or exact matching
  // Optional: The active status to filter by
  "active": true           // Example: A boolean value
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Households successfully returned |
| 400  | Bad Request   | Invalid search parameters    |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | No matching households found |

### 7. Join Household
**HTTP Method and Path**  
```
POST /households/join/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint allows a user to join a specified household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | User successfully joined     |
| 400  | Bad Request   | User already in household    |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 8. Add Member to Household
**HTTP Method and Path**  
```
POST /households/members/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint adds a member (either the current user or another specified member) to a household.

**Request Body Example**  
```jsonc
{
  // Optional: The ID of the member to add
  "member_id": 456         // Example: An integer; if omitted, adds the current user
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Member successfully added    |
| 400  | Bad Request   | Member already in household  |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household or member not found |

### 9. Leave Household
**HTTP Method and Path**  
```
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint allows the current user to remove themselves from a household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | User successfully left       |
| 400  | Bad Request   | User not in household        |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 10. Remove Member from Household
**HTTP Method and Path**  
```
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes a specified member from a household.

**Request Body**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Member successfully removed  |
| 400  | Bad Request   | Member not in household      |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household or member not found |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized if not logged in), authorization issues (e.g., 403 Forbidden if not a household member), and validation errors (e.g., 400 Bad Request for invalid data). To troubleshoot, verify your authentication status first, ensure you are a member of the relevant household, and double-check request payloads for required fields and constraints. If errors persist, review the response details for specific messages and retry with corrected inputs.

## Tips and Tricks
- Always test endpoints in a non-production environment to avoid unintended changes.
- Use unique names for households to prevent conflicts during creation or updates.
- When searching or joining households, provide specific filters to narrow results and improve efficiency.
- For image uploads, ensure files are in supported formats (e.g., JPEG, PNG) to avoid errors.
- Monitor response codes closely; a 2xx code indicates success, while 4xx codes often point to user-related issues that can be resolved by verifying permissions or data.