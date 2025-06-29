## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a new household](#1-create-a-new-household)
  - [2. Update an existing household](#2-update-an-existing-household)
  - [3. Upload or update a household image](#3-upload-or-update-a-household-image)
  - [4. Delete a household's image](#4-delete-a-households-image)
  - [5. Delete an existing household](#5-delete-an-existing-household)
  - [6. Search for households](#6-search-for-households)
  - [7. Join a household](#7-join-a-household)
  - [8. Add a member to a household](#8-add-a-member-to-a-household)
  - [9. Leave a household](#9-leave-a-household)
  - [10. Remove a member from a household](#10-remove-a-member-from-a-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data in the Neatly backend API. It provides functionality for creating, updating, and deleting households, as well as managing members and images. This helps organize shared resources and access controls efficiently. For authentication, users must be logged in; refer to the authentication guide for details on how to authenticate requests.

## Endpoints
This section details the available endpoints for interacting with households.

### 1. Create a new household
- **HTTP Method and Path**  
  ```http
  POST /households
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint creates a new household with a specified name. The user creating the household is automatically added as a member.
- **Request Body Example**  
  ```jsonc
  {                                   // Example request body for creating a household
    "name": "Family Home"           // Required; the unique name of the household (minimum length: 1 character)
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Household successfully created.      |
  | 400  | Bad Request   | Household name already exists.       |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not authorized.              |

### 2. Update an existing household
- **HTTP Method and Path**  
  ```http
  PUT /households
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint updates the details of an existing household, such as its name or active status, if the user is a member.
- **Request Body Example**  
  ```jsonc
  {                                   // Example request body for updating a household
    "name": "Updated Home",         // Optional; the new unique name of the household (minimum length: 1 character)
    "active": true                  // Optional; whether the household is active
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household successfully updated.      |
  | 400  | Bad Request   | New household name already exists.   |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 3. Upload or update a household image
- **HTTP Method and Path**  
  ```http
  POST /households/image
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint uploads or updates an image for the household, replacing any existing image.
- **Request Body Example**  
  No request body is needed, as the image is sent as a multipart form upload.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully uploaded or updated. |
  | 400  | Bad Request   | Invalid file or upload error.        |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 4. Delete a household's image
- **HTTP Method and Path**  
  ```http
  DELETE /households/image
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint removes the image associated with the household.
- **Request Body Example**  
  No request body is needed.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully deleted.          |
  | 400  | Bad Request   | No image exists for the household.   |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 5. Delete an existing household
- **HTTP Method and Path**  
  ```http
  DELETE /households/{household_id}
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint deletes a specified household if the user is a member.
- **Request Body Example**  
  No request body is needed.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Household successfully deleted.      |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 6. Search for households
- **HTTP Method and Path**  
  ```http
  POST /households/search
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint searches for households where the user is a member, using optional filters like ID, name, or active status.
- **Request Body Example**  
  ```jsonc
  {                                   // Example request body for searching households
    "id": 123,                      // Optional; the ID of the household to search for (positive integer)
    "name": "Family",               // Optional; the name of the household (minimum length: 1 character)
    "active": true                  // Optional; whether the household is active
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of matching households returned. |
  | 401  | Unauthorized  | Authentication failed.               |
  | 404  | Not Found     | No households match the search criteria. |

### 7. Join a household
- **HTTP Method and Path**  
  ```http
  POST /households/join/{household_id}
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint allows a user to join a specified household.
- **Request Body Example**  
  No request body is needed.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | User successfully joined the household. |
  | 400  | Bad Request   | User is already in the household.    |
  | 401  | Unauthorized  | Authentication failed.               |
  | 404  | Not Found     | Household not found.                 |

### 8. Add a member to a household
- **HTTP Method and Path**  
  ```http
  POST /households/members
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint adds a member to the household, either by specifying a member ID or using the current user.
- **Request Body Example**  
  ```jsonc
  {                                   // Example request body for adding a member
    "member_id": 456                // Optional; the ID of the member to add (positive integer)
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member successfully added.           |
  | 400  | Bad Request   | Member is already in the household.  |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household or member not found.       |

### 9. Leave a household
- **HTTP Method and Path**  
  ```http
  DELETE /households/members/me
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows the current user to remove themselves from the household.
- **Request Body Example**  
  No request body is needed.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | User successfully left the household. |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 10. Remove a member from a household
- **HTTP Method and Path**  
  ```http
  DELETE /households/members/{member_id}
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint removes a specified member from the household.
- **Request Body Example**  
  No request body is needed.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member successfully removed.         |
  | 400  | Bad Request   | Member is not in the household.      |
  | 401  | Unauthorized  | Authentication failed.               |
  | 403  | Forbidden     | User is not authorized.              |
  | 404  | Not Found     | Household or member not found.       |

## Error Handling
Common errors when using the Households endpoint include authentication failures (e.g., 401 Unauthorized), which occur if the user is not logged in, and authorization issues (e.g., 403 Forbidden), which happen if the user is not a member of the household. For 400 Bad Request errors, check that required fields like household names are unique and meet length constraints. To troubleshoot, verify your request details, ensure proper authentication, and review response details for specific error messages. If issues persist, confirm that the household exists and the user has the necessary permissions.

## Tips and Tricks
- Always include authentication in your requests to avoid common 401 errors.
- Use descriptive names for households to make them easier to search and manage.
- When updating or deleting, double-check that you are operating on the correct household ID to prevent 404 errors.
- For endpoints requiring a household selection, ensure the user has one associated before proceeding.
- Test requests with minimal data first to understand how optional fields affect responses.