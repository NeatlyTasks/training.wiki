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
The Households endpoint allows users to manage household data, such as creating, updating, and searching households, as well as handling members and images. This feature helps organize shared resources and user access in a structured way, promoting collaboration while maintaining security. To use these endpoints, users must follow the authentication guide for logging in.

## Endpoints

### 1. Create a Household
- **HTTP Method and Path**  
  ```
  http POST /households
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint enables an authenticated user to create a new household with a unique name. The user is automatically added as a member.
- **Request Body Example**  
  If a request body is needed, use the following JSON structure:  
  ```jsonc
  {
    "name": "Family Home"  // Required; a string with at least 1 character for the household name
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Household successfully created.      |
  | 400  | Bad Request   | Household name already exists.       |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User lacks permission.               |

### 2. Update a Household
- **HTTP Method and Path**  
  ```
  http PUT /households
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to update details like the name or active status.
- **Request Body Example**  
  If a request body is needed, use the following JSON structure:  
  ```jsonc
  {
    "name":   "Updated Home"  // Optional; a string with at least 1 character for the new name
    "active": true            // Optional; a boolean to set the active status
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Household successfully updated.      |
  | 400  | Bad Request   | New name is already taken.           |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 3. Upload Household Image
- **HTTP Method and Path**  
  ```
  http POST /households/image
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to upload or update an image for the household.
- **Request Body Example**  
  This endpoint uses multipart form data for file upload. No JSON body is needed, but include a file field.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully uploaded.         |
  | 400  | Bad Request   | Invalid file or other error.         |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 4. Delete Household Image
- **HTTP Method and Path**  
  ```
  http DELETE /households/image
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to remove the associated image.
- **Request Body Example**  
  No request body is needed for this endpoint.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | Image successfully deleted.          |
  | 400  | Bad Request   | No image exists to delete.           |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 5. Delete a Household
- **HTTP Method and Path**  
  ```
  http DELETE /households/{household_id}
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint allows a household member to delete the household entirely.
- **Request Body Example**  
  No request body is needed for this endpoint.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Household successfully deleted.      |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 6. Search Households
- **HTTP Method and Path**  
  ```
  http POST /households/search
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint allows an authenticated user to search for households they are a member of using filters like ID, name, or active status.
- **Request Body Example**  
  If a request body is needed, use the following JSON structure:  
  ```jsonc
  {
    "id":     123            // Optional; a positive integer for the household ID
    "name":   "Home"         // Optional; a string with at least 1 character for the name
    "active": true           // Optional; a boolean for the active status
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 200  | OK            | List of matching households returned.|
  | 401  | Unauthorized  | User is not logged in.               |
  | 404  | Not Found     | No households match the search.      |

### 7. Join a Household
- **HTTP Method and Path**  
  ```
  http POST /households/join/{household_id}
  ```
- **Authentication**  
  Requires the user to be logged in.
- **Description**  
  This endpoint allows an authenticated user to join a specified household.
- **Request Body Example**  
  No request body is needed for this endpoint.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | User successfully joined the household. |
  | 400  | Bad Request   | User is already in the household.    |
  | 401  | Unauthorized  | User is not logged in.               |
  | 404  | Not Found     | Household not found.                 |

### 8. Add Member to Household
- **HTTP Method and Path**  
  ```
  http POST /households/members
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to add another member to the household.
- **Request Body Example**  
  If a request body is needed, use the following JSON structure:  
  ```jsonc
  {
    "member_id": 456  // Optional; a positive integer for the member ID to add
  }
  ```
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 201  | Created       | Member successfully added.           |
  | 400  | Bad Request   | Member is already in the household.  |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household or member not found.       |

### 9. Leave Household
- **HTTP Method and Path**  
  ```
  http DELETE /households/members/me
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to remove themselves from the household.
- **Request Body Example**  
  No request body is needed for this endpoint.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | User successfully left the household.|
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household not found.                 |

### 10. Remove Member from Household
- **HTTP Method and Path**  
  ```
  http DELETE /households/members/{member_id}
  ```
- **Authentication**  
  Requires the user to be logged in and have a household selected.
- **Description**  
  This endpoint allows a household member to remove another member from the household.
- **Request Body Example**  
  No request body is needed for this endpoint.
- **HTTP Responses**  
  | Code | Name          | Description                          |
  |------|---------------|--------------------------------------|
  | 204  | No Content    | Member successfully removed.         |
  | 400  | Bad Request   | Member is not in the household.      |
  | 401  | Unauthorized  | User is not logged in.               |
  | 403  | Forbidden     | User is not a member of the household. |
  | 404  | Not Found     | Household or member not found.       |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized if not logged in), permission issues (e.g., 403 Forbidden if not a household member), and resource not found errors (e.g., 404 Not Found for invalid IDs). To troubleshoot, first verify your login status and ensure you have the correct household selected. Check request details like IDs or names for accuracy, and review response descriptions for specific details. If errors persist, confirm that your requests match the required formats and try testing with minimal data.

## Tips and Tricks
- Always include necessary authentication when making requests to avoid common 401 errors.
- Use the search endpoint to verify household details before performing actions like updates or deletions.
- When adding or removing members, double-check member IDs to prevent 404 errors.
- For image uploads, ensure files are in a supported format to minimize failures.
- Test endpoints in a development environment first to understand response behaviors and refine your requests.