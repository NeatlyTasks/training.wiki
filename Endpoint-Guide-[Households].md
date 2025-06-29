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
The Households endpoint allows users to manage household data, including creation, updates, and member interactions. This feature helps organize shared resources and user access, making it easier to collaborate on tasks or share information securely. To use these endpoints, users must be authenticated as described in the authentication guide.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint includes a description, authentication requirements, HTTP method and path, request body examples (where applicable), and possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household, automatically adding the authenticated user as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**:
  ```jsonc
  {
    "name": "Family Home"  // Required: A unique string with at least 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | Household created successfully       |
  | 400  | Bad Request       | Household name already exists        |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |

### 2. Update Household
- **Description**: Updates an existing household's details, such as name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**:
  ```jsonc
  {
    "name":   "Updated Home"  // Optional: A unique string with at least 1 character
    "active": true            // Optional: A boolean value indicating active status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Household updated successfully       |
  | 400  | Bad Request       | New name already exists              |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household not found                  |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image/
  ```
- **Request Body Example**:
  Note: This endpoint uses multipart/form-data for file uploads. The schema includes a file field.
  ```jsonc
  {
    "file": "example.jpg"  // Required: The image file to upload
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Image uploaded successfully          |
  | 400  | Bad Request       | Invalid file or request              |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household not found                  |

### 4. Delete Household Image
- **Description**: Deletes the image associated with a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image/
  ```
- **Request Body Example**: No request body is needed, as this endpoint operates on the selected household.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Image deleted successfully           |
  | 400  | Bad Request       | No image exists for the household    |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household not found                  |

### 5. Delete Household
- **Description**: Deletes a specified household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | Household deleted successfully       |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household not found                  |

### 6. Search Households
- **Description**: Searches for households that the user is a member of based on filters.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":     123          // Optional: A positive integer for household ID
    "name":   "Home"       // Optional: A string with at least 1 character
    "active": true         // Optional: A boolean value for active status
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Households found successfully        |
  | 401  | Unauthorized      | Authentication failed                |
  | 404  | Not Found         | No households match the search       |

### 7. Join Household
- **Description**: Allows a user to join a specified household.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body Example**: No request body is needed, as the household ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | User joined successfully             |
  | 400  | Bad Request       | User already in household            |
  | 401  | Unauthorized      | Authentication failed                |
  | 404  | Not Found         | Household not found                  |

### 8. Add Member to Household
- **Description**: Adds a member to a household, either the current user or another specified member.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "member_id": 456  // Optional: A positive integer for the member ID; if omitted, uses current user
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | Member added successfully            |
  | 400  | Bad Request       | Member already in household          |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household or member not found        |

### 9. Leave Household
- **Description**: Allows a user to remove themselves from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | User left successfully               |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household not found                  |

### 10. Remove Member from Household
- **Description**: Removes a specified member from a household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | Member removed successfully          |
  | 400  | Bad Request       | Member not in household              |
  | 401  | Unauthorized      | Authentication failed                |
  | 403  | Forbidden         | User not authorized                  |
  | 404  | Not Found         | Household or member not found        |

## Error Handling
Common errors when using the Households endpoints include authentication failures (e.g., 401 Unauthorized), which occur if the user is not logged in, and authorization issues (e.g., 403 Forbidden), which happen if the user lacks access to the household. For 404 Not Found errors, verify that the household or member ID exists. To troubleshoot, check authentication status first, ensure all required fields in requests are provided, and confirm that the user is a member of the relevant household. If errors persist, review the request details for constraints like unique names or valid IDs.

## Tips and Tricks
- Always include only the necessary fields in request bodies to avoid validation errors.
- Use the search endpoint to verify household details before performing actions like updates or deletions.
- Ensure household names are unique and meet the minimum length requirement to prevent common errors.
- Test endpoints in a non-production environment to understand response behaviors.
- If managing multiple households, select the correct one in advance to meet authentication requirements.