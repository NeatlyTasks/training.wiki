## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a Household](#1-create-a-household)
  - [2. Update a Household](#2-update-a-household)
  - [3. Upload a Household Image](#3-upload-a-household-image)
  - [4. Delete a Household Image](#4-delete-a-household-image)
  - [5. Delete a Household](#5-delete-a-household)
  - [6. Search Households](#6-search-households)
  - [7. Join a Household](#7-join-a-household)
  - [8. Leave a Household](#8-leave-a-household)
  - [9. Remove a Member from a Household](#9-remove-a-member-from-a-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household groups within the Neatly backend API. This feature enables collaboration by creating shared spaces for members to organize and interact with resources. Benefits include streamlined group management, such as adding or removing members, updating details, and searching for specific households.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create a Household
- **Description**: This endpoint creates a new household with a specified name. The user creating the household is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: The request body must include a JSON object with the household details. The `name` field is required.
  ```jsonc
  {
    "name": "Family Home"  // Required, string with a minimum length of 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 201  | Created         | Household successfully created |
  | 400  | Bad Request     | Invalid input or household name already exists |
  | 401  | Unauthorized    | Authentication failed |

### 2. Update a Household
- **Description**: This endpoint updates an existing household's details, such as its name or active status. Only the fields provided in the request are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**: The request body is optional and can include any combination of updatable fields. All fields are optional.
  ```jsonc
  {
    "name":   "Updated Home"  // Optional, string with a minimum length of 1 character
    "active": true            // Optional, boolean indicating whether the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Household successfully updated |
  | 400  | Bad Request     | Invalid input or name conflict |
  | 403  | Forbidden       | User not authorized to update |
  | 404  | Not Found       | Household not found |

### 3. Upload a Household Image
- **Description**: This endpoint uploads or updates an image for a household, such as a profile picture. The image is associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**: This endpoint uses multipart/form-data for file uploads, not JSON. Provide a file in a field named `file`.
  - No JSON request body is needed; instead, send a multipart form with the image file.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Image successfully uploaded or updated |
  | 400  | Bad Request     | Invalid file or other input error |
  | 403  | Forbidden       | User not authorized to update |
  | 404  | Not Found       | Household not found |

### 4. Delete a Household Image
- **Description**: This endpoint removes the image associated with a household, if one exists.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example**: No request body is needed as the endpoint operates on the currently selected household.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Image successfully deleted |
  | 400  | Bad Request     | No image exists to delete |
  | 403  | Forbidden       | User not authorized to delete |
  | 404  | Not Found       | Household not found |

### 5. Delete a Household
- **Description**: This endpoint permanently deletes a household. All associated data may be removed.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**: No request body is needed as the household ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | Household successfully deleted |
  | 403  | Forbidden       | User not authorized to delete |
  | 404  | Not Found       | Household not found |

### 6. Search Households
- **Description**: This endpoint searches for households that the user is a member of, using optional filters like ID, name, or active status. If no filters are provided, it returns all households the user belongs to.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: The request body is optional and can include any combination of search filters. All fields are optional.
  ```jsonc
  {
    "id":     123             // Optional, positive integer for household ID
    "name":   "Home Search"   // Optional, string with a minimum length of 1 character
    "active": true            // Optional, boolean to filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | List of matching households returned |
  | 400  | Bad Request     | Invalid search parameters |
  | 401  | Unauthorized    | Authentication failed |
  | 404  | Not Found       | Household not found for specific ID search |

### 7. Join a Household
- **Description**: This endpoint allows a user to join an existing household by providing the household ID. The user is added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body Example**: The request body is optional. If provided, it can specify a member ID, but typically the current user is used.
  ```jsonc
  {
    "member_id": 456  // Optional, positive integer for the member ID to add (defaults to current user)
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 201  | Created         | User successfully joined the household |
  | 400  | Bad Request     | User already in household or invalid input |
  | 401  | Unauthorized    | Authentication failed |
  | 404  | Not Found       | Household or member not found |

### 8. Leave a Household
- **Description**: This endpoint allows a user to remove themselves from a household they are currently a member of.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**: No request body is needed as the endpoint uses the current user's context.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | User successfully left the household |
  | 400  | Bad Request     | User not in household |
  | 403  | Forbidden       | User not authorized |
  | 404  | Not Found       | Household not found |

### 9. Remove a Member from a Household
- **Description**: This endpoint allows a household member to remove another member from the same household by specifying the member's ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**: No request body is needed as the member ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | Member successfully removed |
  | 400  | Bad Request     | Member not in household |
  | 403  | Forbidden       | User not authorized to remove members |
  | 404  | Not Found       | Household or member not found |

## Error Handling
Common errors when using the Households endpoints include authentication failures, authorization issues, and invalid input. Here are some troubleshooting steps:
- **401 Unauthorized**: Ensure you are logged in and using a valid authentication method. Check the [Security Guide](Endpoint-Guide-[Security]) for details on authentication.
- **403 Forbidden**: Verify that you are a member of the household or have the necessary permissions. Try selecting a household if required.
- **404 Not Found**: Confirm that the household or member ID exists. Use the search endpoint to verify IDs before other operations.
- **400 Bad Request**: Review the request body for required fields, constraints (e.g., unique names), or invalid data types. Ensure strings meet minimum length requirements.
- For any error, inspect the response detail for specific messages and adjust your request accordingly. If issues persist, verify your API client setup.

## Tips and Tricks
- Always use the search endpoint to list available households before performing actions like updates or deletions to avoid 404 errors.
- When creating or updating households, keep names unique and concise to prevent conflicts.
- For image uploads, ensure the file is in a supported format and size to avoid processing errors.
- Handle authentication carefully; endpoints requiring a household selection may need prior context setup.
- Use optional fields in request bodies strategically to minimize data transfer, especially for updates and searches.
- Test endpoints in a development environment first to understand response behaviors and error conditions.