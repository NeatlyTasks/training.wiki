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
  - [8. Leave Household](#8-leave-household)
  - [9. Remove Member from Household](#9-remove-member-from-household)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint enables users to manage household groups within the Neatly backend API. This includes creating, updating, and searching for households, which helps organize shared resources and member collaborations efficiently. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household
- **Description**: Creates a new household with a unique name. The user creating the household is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**: A JSON object is required. The example below shows all possible attributes based on the schema.
  ```jsonc
  {
    "name": "Family Home"  // Required: string, minimum length 1
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 201  | Created   | Household created successfully       |
  | 400  | Bad Request | Household name already exists        |

### 2. Update Household
- **Description**: Updates an existing household's details, such as its name or active status, for households the user is a member of.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**: A JSON object is required. All attributes are optional, and only provided fields are updated.
  ```jsonc
  {
    "name":   "Updated Name",  // Optional: string, minimum length 1
    "active": true             // Optional: boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | Household updated successfully       |
  | 400  | Bad Request | New household name already exists    |
  | 403  | Forbidden  | Not authorized to update household   |
  | 404  | Not Found  | Household not found                  |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for a household. The image is associated with the household the user is a member of.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body**: No JSON body is used. Instead, send a multipart/form-data request with a field named "file" containing the image file to upload.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | Image uploaded successfully          |
  | 403  | Forbidden  | Not authorized to update household   |
  | 404  | Not Found  | Household not found                  |

### 4. Delete Household Image
- **Description**: Deletes the image associated with a household. The household must be one the user is a member of.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed, as the operation acts on the currently selected household.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | Image deleted successfully           |
  | 400  | Bad Request | No image exists for the household    |
  | 403  | Forbidden  | Not authorized to delete household image |
  | 404  | Not Found  | Household not found                  |

### 5. Delete Household
- **Description**: Deletes an entire household. Only members of the household can perform this action.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 204  | No Content | Household deleted successfully       |
  | 403  | Forbidden  | Not authorized to delete household   |
  | 404  | Not Found  | Household not found                  |

### 6. Search Households
- **Description**: Searches for households that the user is a member of using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**: A JSON object is required. All attributes are optional, and if no filters are provided, it returns all households the user is a member of.
  ```jsonc
  {
    "id":     123,           // Optional: positive integer
    "name":   "Search Term", // Optional: string, minimum length 1
    "active": true           // Optional: boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 200  | OK        | Households found successfully        |
  | 404  | Not Found  | Household not found (if searching by ID) |

### 7. Join Household
- **Description**: Allows a user to join an existing household by providing the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body**: No request body is needed, as the operation uses the current user.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 201  | Created   | Member joined household successfully |
  | 400  | Bad Request | Member is already in the household   |
  | 404  | Not Found  | Household not found                  |

### 8. Leave Household
- **Description**: Allows a user to remove themselves from a household they are currently a member of.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as the operation acts on the current user and selected household.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 204  | No Content | Member left household successfully   |
  | 403  | Forbidden  | Not authorized to leave household    |
  | 404  | Not Found  | Household not found                  |

### 9. Remove Member from Household
- **Description**: Allows a household member to remove another member from the same household by specifying the member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name      | Description                          |
  |------|-----------|--------------------------------------|
  | 204  | No Content | Member removed successfully          |
  | 400  | Bad Request | Member is not in the household       |
  | 403  | Forbidden  | Not authorized to remove members     |
  | 404  | Not Found  | Household or member not found        |

## Error Handling
- **400 Bad Request**: Occurs when invalid input is provided, such as a duplicate household name or missing required fields. Troubleshooting: Verify that all required fields are included and data constraints are met, such as string length or uniqueness.
- **403 Forbidden**: Happens when the user lacks permission, for example, not being a member of the household. Troubleshooting: Ensure the user is authenticated and has the correct household selected or membership.
- **404 Not Found**: Triggered when a resource, like a household or member, does not exist. Troubleshooting: Confirm the IDs or names used in the request are correct and the resource exists.
- **General Advice**: Always check the response body for detailed error messages. If errors persist, review authentication status or consult the [Security Guide](Endpoint-Guide-[Security]) for login issues.

## Tips and Tricks
- Ensure you are logged in before attempting any household operations, as most endpoints require authentication.
- Use the search endpoint to list all households you are part of if unsure of IDs or names.
- When updating or managing households, only provide fields that need to change to avoid unnecessary errors.
- For file uploads, use tools like Postman or curl to handle multipart/form-data requests easily.
- Regularly verify household membership after actions like joining or leaving to maintain accurate user associations.