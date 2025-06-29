## Overview

The Households endpoint in the Neatly backend API allows users to manage household-related data, such as creating, updating, and searching households, as well as managing members and images. This feature promotes organization and collaboration among users by providing a structured way to group and share information. To use these endpoints, users must be authenticated; refer to the authentication guide for details on logging in.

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

## Endpoints

### 1. Create Household

```http
POST /households
```

**Authentication:** Requires the user to be logged in.

**Description:** This endpoint creates a new household with a specified name. The user creating the household is automatically added as a member.

**Request Body Example:**

```jsonc
{
  "name": "Family Home"  // Required; a string with at least one character, representing the household name
}
```

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The household was created successfully. |
| 400  | Bad Request   | The request contains invalid data, such as a duplicate name. |
| 401  | Unauthorized  | The user is not authenticated.      |

### 2. Update Household

```http
PUT /households
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint updates an existing household's details, such as its name or active status, for households the user is a member of.

**Request Body Example:**

```jsonc
{
  "name": "Updated Home"   // Optional; a string with at least one character, for updating the household name
  "active": true           // Optional; a boolean indicating whether the household is active
}
```

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The household was updated successfully. |
| 400  | Bad Request   | The request contains invalid data, such as a duplicate name. |
| 403  | Forbidden     | The user is not authorized to update this household. |
| 404  | Not Found     | The household was not found.         |

### 3. Upload Household Image

```http
POST /households/image
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint uploads or updates an image for a household, replacing any existing image.

**Request Body Example:** This endpoint uses multipart/form-data for file uploads. The example below represents the form data.

```jsonc
{
  "file": "household_image.jpg"  // Required; the image file to upload, such as a JPEG or PNG
}
```

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was uploaded successfully. |
| 400  | Bad Request   | The request contains invalid data.   |
| 403  | Forbidden     | The user is not authorized to update this household. |
| 404  | Not Found     | The household was not found.         |

### 4. Delete Household Image

```http
DELETE /households/image
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint removes the image associated with a household.

**Request Body:** No request body is needed.

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The image was deleted successfully.  |
| 400  | Bad Request   | No image exists for the household.   |
| 403  | Forbidden     | The user is not authorized to delete this household's image. |
| 404  | Not Found     | The household was not found.         |

### 5. Delete Household

```http
DELETE /households/{household_id}
```

**Authentication:** Requires the user to be logged in.

**Description:** This endpoint deletes a specified household, provided the user is a member.

**Request Body:** No request body is needed.

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The household was deleted successfully. |
| 403  | Forbidden     | The user is not authorized to delete this household. |
| 404  | Not Found     | The household was not found.         |

### 6. Search Households

```http
POST /households/search
```

**Authentication:** Requires the user to be logged in.

**Description:** This endpoint searches for households that the user is a member of, using optional filters like ID, name, or active status.

**Request Body Example:**

```jsonc
{
  "id": 123                  // Optional; a positive integer for searching by household ID
  "name": "Family"           // Optional; a string with at least one character, for searching by name
  "active": true             // Optional; a boolean for filtering by active status
}
```

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 200  | OK            | The search returned matching households. |
| 404  | Not Found     | No households matched the search criteria. |

### 7. Join Household

```http
POST /households/join/{household_id}
```

**Authentication:** Requires the user to be logged in.

**Description:** This endpoint allows a user to join a specified household.

**Request Body:** No request body is needed.

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The user joined the household successfully. |
| 400  | Bad Request   | The user is already in the household. |
| 404  | Not Found     | The household was not found.         |

### 8. Add Member to Household

```http
POST /households/members
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint adds a member to a household, either the current user or another specified member.

**Request Body Example:**

```jsonc
{
  "member_id": 456          // Optional; a positive integer for the ID of the member to add
}
```

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 201  | Created       | The member was added successfully.   |
| 400  | Bad Request   | The member is already in the household. |
| 404  | Not Found     | The member or household was not found. |

### 9. Leave Household

```http
DELETE /households/members/me
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint allows the current user to leave a household.

**Request Body:** No request body is needed.

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The user left the household successfully. |
| 403  | Forbidden     | The user is not authorized to leave this household. |

### 10. Remove Member from Household

```http
DELETE /households/members/{member_id}
```

**Authentication:** Requires the user to be logged in and have a household selected.

**Description:** This endpoint removes a specified member from a household.

**Request Body:** No request body is needed.

**HTTP Response Table:**

| Code | Name          | Description                          |
|------|---------------|--------------------------------------|
| 204  | No Content    | The member was removed successfully. |
| 400  | Bad Request   | The member is not in the household.  |
| 403  | Forbidden     | The user is not authorized to remove members. |
| 404  | Not Found     | The member or household was not found. |

## Error Handling

Common errors when using the Households endpoints include authentication issues (e.g., 401 Unauthorized if not logged in), authorization problems (e.g., 403 Forbidden if not a household member), and data validation errors (e.g., 400 Bad Request for invalid input). To troubleshoot, first verify your authentication status by checking if you can access other protected endpoints. Ensure all required fields are provided and meet the specified constraints, such as unique names or valid IDs. If errors persist, review the response details for specific messages and retry the request after correcting the issue.

## Tips and Tricks

When working with Households endpoints, always include necessary authentication to avoid repeated errors. Use the search endpoint to verify household details before performing actions like updates or deletions. For endpoints involving members, confirm the member's ID in advance to prevent not-found errors. Batch related operations, such as creating a household and then adding members, to streamline your workflow. Regularly test requests with optional parameters to understand how they filter results effectively.