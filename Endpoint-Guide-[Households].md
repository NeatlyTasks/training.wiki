## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household-related data in the Neatly backend API. This includes creating, updating, and deleting households, as well as managing members and images. Using this endpoint helps organize shared resources efficiently among users. Note that all endpoints require authentication; refer to the authentication guide for details on how to log in.

## Endpoints
This section details the available endpoints for interacting with households. Each endpoint is listed with its method, path, authentication requirements, description, request body (if applicable), and possible HTTP responses.

### 1. Create a Household
- **Method and Path**: POST /households
- **Authentication**: Requires the user to be logged in
- **Description**: Creates a new household with a unique name. The user creating the household is automatically added as a member.
- **Request Body Example**:
  ```jsonc
  {
    "name": "string"  // Required; the unique name of the household
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | Household successfully created       |
  | 400  | Bad Request       | Household name already exists        |

### 2. Update a Household
- **Method and Path**: PUT /households
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Updates the name or active status of an existing household. Only the provided fields are updated.
- **Request Body Example**:
  ```jsonc
  {
    "name": "string",    // Optional; new name for the household
    "active": boolean    // Optional; whether the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Household successfully updated       |
  | 400  | Bad Request       | New name is already taken            |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household not found                  |

### 3. Upload Household Image
- **Method and Path**: POST /households/image/
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Uploads or updates an image for the household.
- **Request Body Example**:
  ```jsonc
  {
    "file": "file"  // Required; the image file to upload
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Image successfully uploaded          |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household not found                  |

### 4. Delete Household Image
- **Method and Path**: DELETE /households/image/
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Deletes the image associated with the household.
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | Image successfully deleted           |
  | 400  | Bad Request       | No image exists for the household    |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household not found                  |

### 5. Delete a Household
- **Method and Path**: DELETE /households/{household_id}
- **Authentication**: Requires the user to be logged in
- **Description**: Deletes an existing household. Only members of the household can perform this action.
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | Household successfully deleted       |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household not found                  |

### 6. Search Households
- **Method and Path**: POST /households/search/
- **Authentication**: Requires the user to be logged in
- **Description**: Searches for households that the user is a member of, using filters like ID, name, or active status.
- **Request Body Example**:
  ```jsonc
  {
    "id": integer,     // Optional; the ID of the household to search
    "name": "string",  // Optional; the name of the household
    "active": boolean  // Optional; the active status of the household
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 200  | OK                | List of matching households returned |
  | 404  | Not Found         | Household not found for the ID       |

### 7. Join a Household
- **Method and Path**: POST /households/join/{household_id}
- **Authentication**: Requires the user to be logged in
- **Description**: Allows a user to join a specified household.
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | User successfully joined             |
  | 400  | Bad Request       | User is already in the household     |
  | 404  | Not Found         | Household not found                  |

### 8. Add Member to Household
- **Method and Path**: POST /households/members/
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Adds a member to the household, either the current user or another specified member.
- **Request Body Example**:
  ```jsonc
  {
    "member_id": integer  // Optional; the ID of the member to add
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 201  | Created           | Member successfully added            |
  | 400  | Bad Request       | Member is already in the household   |
  | 404  | Not Found         | Household or member not found        |

### 9. Leave a Household
- **Method and Path**: DELETE /households/members/me
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Allows the current user to remove themselves from the household.
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | User successfully left               |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household not found                  |

### 10. Remove Member from Household
- **Method and Path**: DELETE /households/members/{member_id}
- **Authentication**: Requires the user to be logged in and have a household selected
- **Description**: Removes a specified member from the household.
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name              | Description                          |
  |------|-------------------|--------------------------------------|
  | 204  | No Content        | Member successfully removed          |
  | 400  | Bad Request       | Member is not in the household       |
  | 403  | Forbidden         | User is not authorized               |
  | 404  | Not Found         | Household or member not found        |

## Error Handling
Common errors when using the Households endpoints include authentication failures, such as not being logged in or not having a household selected, which result in 401 Unauthorized or 403 Forbidden responses. Other frequent issues are 400 Bad Request for invalid data (e.g., duplicate names) and 404 Not Found for non-existent resources. To troubleshoot, verify your authentication status first, ensure all required fields in the request body are provided and correctly formatted, and double-check resource IDs. If errors persist, review the API response details for specific messages and consult the authentication guide if needed.

## Tips and Tricks
- Always include only the necessary fields in request bodies to avoid unnecessary errors.
- Use the search endpoint to verify household details before performing updates or deletions.
- Test endpoints in a development environment to understand response behaviors.
- If managing multiple households, ensure the correct one is selected by checking your authentication context.
- Keep request bodies minimal and use optional fields judiciously for efficient API interactions.