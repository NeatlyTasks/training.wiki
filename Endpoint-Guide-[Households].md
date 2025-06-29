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
The Households endpoint allows users to manage household-related data in the Neatly backend API. This includes creating, updating, and deleting households, as well as managing members and images. Using this endpoint helps organize shared resources and user access efficiently. Note that all endpoints require authentication; for details, refer to the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint includes the necessary HTTP method, authentication requirements, description, request body examples, and possible response codes.

### 1. Create a Household
**HTTP Method and Path**  
```http
POST /households
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint creates a new household with a unique name. The user creating the household is automatically added as a member.

**Request Body Example**  
```jsonc
{
  // name: Required string; must be at least 1 character long; the unique name of the household
  "name": "Family Home"
}
```

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Household successfully created |
| 400  | Bad Request   | Household name already exists |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |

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
  // name: Optional string; must be at least 1 character long; new unique name for the household
  "name": "Updated Home",
  // active: Optional boolean; indicates whether the household is active
  "active": true
}
```

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household successfully updated |
| 400  | Bad Request   | New household name already exists |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 3. Upload Household Image
**HTTP Method and Path**  
```http
POST /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint uploads or updates an image for a household, replacing any existing image.

**Request Body Example**  
```jsonc
{
  // file: Required file; the image file to upload for the household
  "file": <file object>  // Example: a PNG or JPEG file
}
```

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household image successfully uploaded |
| 400  | Bad Request   | Invalid file or other error  |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 4. Delete Household Image
**HTTP Method and Path**  
```http
DELETE /households/image/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes the image associated with a household.

**Request Body**  
No request body is needed.

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | Household image successfully deleted |
| 400  | Bad Request   | No image exists for deletion |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 5. Delete a Household
**HTTP Method and Path**  
```http
DELETE /households/{household_id}
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint deletes a specified household, provided the user is a member.

**Request Body**  
No request body is needed.

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Household successfully deleted |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 6. Search Households
**HTTP Method and Path**  
```http
POST /households/search/
```

**Authentication**  
Requires the user to be logged in.

**Description**  
This endpoint searches for households that the user is a member of, using optional filters like ID, name, or active status.

**Request Body Example**  
```jsonc
{
  // id: Optional positive integer; the specific household ID to search for
  "id": 123,
  // name: Optional string; must be at least 1 character long; the name to search for
  "name": "Family",
  // active: Optional boolean; filters households by active status
  "active": true
}
```

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 200  | OK            | List of matching households returned |
| 401  | Unauthorized  | Authentication failed        |
| 404  | Not Found     | No households match the search |
| 403  | Forbidden     | User not authorized          |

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

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | User successfully joined the household |
| 400  | Bad Request   | User is already in the household |
| 401  | Unauthorized  | Authentication failed        |
| 404  | Not Found     | Household not found          |

### 8. Add Member to Household
**HTTP Method and Path**  
```http
POST /households/members/
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint adds a member (either the current user or another specified member) to a household.

**Request Body Example**  
```jsonc
{
  // member_id: Optional positive integer; the ID of the member to add; if omitted, adds the current user
  "member_id": 456
}
```

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 201  | Created       | Member successfully added    |
| 400  | Bad Request   | Member is already in the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household or member not found |

### 9. Leave Household
**HTTP Method and Path**  
```http
DELETE /households/members/me
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint allows the current user to remove themselves from a household.

**Request Body**  
No request body is needed.

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | User successfully left the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household not found          |

### 10. Remove Member from Household
**HTTP Method and Path**  
```http
DELETE /households/members/{member_id}
```

**Authentication**  
Requires the user to be logged in and have a household selected.

**Description**  
This endpoint removes a specified member from a household.

**Request Body**  
No request body is needed.

**HTTP Responses**  
| Code | Name          | Description                  |
|------|---------------|------------------------------|
| 204  | No Content    | Member successfully removed  |
| 400  | Bad Request   | Member is not in the household |
| 401  | Unauthorized  | Authentication failed        |
| 403  | Forbidden     | User not authorized          |
| 404  | Not Found     | Household or member not found |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized if not logged in), authorization issues (e.g., 403 Forbidden if not a household member), and resource not found errors (e.g., 404 Not Found for invalid IDs). To troubleshoot, verify your authentication status first, ensure you are a member of the relevant household, and double-check IDs and data in your requests. If errors persist, review the response descriptions for specific details and retry with corrected inputs.

## Tips and Tricks
- Always test endpoints in a development environment before production to avoid unintended changes.
- Use unique names for households to prevent conflicts and errors.
- When searching or updating, provide only the necessary filters or fields to keep requests efficient.
- Handle image uploads with appropriate file types (e.g., PNG or JPEG) to minimize errors.
- Monitor response codes closely; for example, a 400 error often indicates a data validation issue, so review your request body for required fields or constraints.