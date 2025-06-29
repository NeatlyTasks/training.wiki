## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a new household](#1-create-a-new-household)
  - [2. Update an existing household](#2-update-an-existing-household)
  - [3. Upload household image](#3-upload-household-image)
  - [4. Delete household image](#4-delete-household-image)
  - [5. Delete household](#5-delete-household)
  - [6. Search households](#6-search-households)
  - [7. Join household](#7-join-household)
  - [8. Add member to household](#8-add-member-to-household)
  - [9. Leave household](#9-leave-household)
  - [10. Remove member from household](#10-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data, such as creating, updating, and searching households, as well as handling members and images. This feature helps organize shared resources and permissions efficiently, making it easier for users to collaborate. Note that all endpoints require authentication; for details, refer to the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint includes the necessary information for making requests.

### 1. Create a new household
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
{  // Required: All attributes must be provided
  "name": "Family Home"  // String; must be unique and cannot be empty
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Household successfully created |
| 400  | Bad Request   | Invalid input, such as a duplicate name |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |

### 2. Update an existing household
**HTTP Method and Path**  
```http
PUT /households
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint updates the details of an existing household, such as its name or active status, for users who are members of that household.

**Request Body Example**  
```jsonc
{  // Optional: Provide only the fields you want to update
  "name": "Updated Home Name",  // String; must be unique if provided
  "active": true  // Boolean; indicates if the household is active
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household successfully updated |
| 400  | Bad Request   | Invalid input, such as a duplicate name |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household does not exist     |

### 3. Upload household image
**HTTP Method and Path**  
```http
POST /households/image
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint uploads or updates an image for a household. The image is associated with the selected household for users who are members.

**Request Body Example**  
No JSON request body is needed; use multipart/form-data to upload the file (e.g., via a form field named "file").

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully uploaded  |
| 400  | Bad Request   | Invalid file or input        |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household does not exist     |

### 4. Delete household image
**HTTP Method and Path**  
```http
DELETE /households/image
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes the image associated with a household for users who are members.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Image successfully deleted   |
| 400  | Bad Request   | No image exists for deletion |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household does not exist     |

### 5. Delete household
**HTTP Method and Path**  
```http
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint deletes a specified household for users who are members of it.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Household successfully deleted |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household does not exist     |

### 6. Search households
**HTTP Method and Path**  
```http
POST /households/search
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint searches for households that the user is a member of, using filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{  // Optional: Provide any combination of filters
  "id": 123,  // Integer; searches for a specific household ID
  "name": "Home Search",  // String; partial or exact match for name
  "active": true  // Boolean; filters by active status
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | List of matching households returned |
| 401  | Unauthorized  | Authentication failed        |
| 404  | Not Found     | No households match the search |

### 7. Join household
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
| 201  | Created       | User successfully joined the household |
| 400  | Bad Request   | User is already a member     |
| 401  | Unauthorized  | Authentication failed        |
| 404  | Not Found     | Household does not exist     |

### 8. Add member to household
**HTTP Method and Path**  
```http
POST /households/members
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint adds a member (by ID) to the selected household for users who are already members.

**Request Body Example**  
```jsonc
{  // Optional: If not provided, adds the current user
  "member_id": 456  // Integer; ID of the member to add
}
```

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Member successfully added    |
| 400  | Bad Request   | Member is already in the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household or member does not exist |

### 9. Leave household
**HTTP Method and Path**  
```http
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint allows a user to remove themselves from the selected household.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | User successfully left the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household does not exist     |

### 10. Remove member from household
**HTTP Method and Path**  
```http
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes a specified member from the selected household for users who are members.

**Request Body Example**  
No request body is needed.

**HTTP Response Table**  

| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Member successfully removed  |
| 400  | Bad Request   | Member is not in the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not a member of the household |
| 404  | Not Found     | Household or member does not exist |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized if not logged in), authorization issues (e.g., 403 Forbidden if not a household member), and invalid inputs (e.g., 400 Bad Request for duplicates or missing data). To troubleshoot, verify your authentication status first, ensure you are a member of the relevant household, and double-check request data for accuracy. If errors persist, review the response details for specific messages and retry with corrected inputs.

## Tips and Tricks
- Always test endpoints in a development environment before production to avoid unintended changes.
- Use unique and descriptive names for households to prevent conflicts.
- When searching or updating, include only necessary filters or fields to keep requests efficient.
- For image uploads, ensure files are in a supported format and within size limits to avoid errors.
- Monitor response codes closely; a 2xx code indicates success, while 4xx codes often point to user-related issues that can be fixed by adjusting requests.