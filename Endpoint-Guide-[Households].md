## Table of Contents

- [Overview](#overview)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview

The Households API provides a way to manage household groups within the Neatly platform. Households allow users to organize members, share resources, and collaborate effectively. Whether you're creating a new household, updating details, or managing members, this API offers the tools to streamline these tasks. For information on how to authenticate and access these endpoints, please refer to the Authentication Guide.

## Endpoints

### 1. Create a Household

- **Method and Path**: `POST /households/`
- **Authentication**: Requires the user to be logged in.
- **Description**: Creates a new household with a unique name. The user who creates the household is automatically added as a member.

**Request Body Example**:
```jsonc
{
  "name": "My Family Home"  // Required: Unique name for the household, max 100 characters
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 201  | Created              | Household created successfully.         |
| 400  | Bad Request          | Household name already exists or invalid input. |

### 2. Update a Household

- **Method and Path**: `PUT /households/`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Updates the name or active status of the selected household. Only provided fields are updated.

**Request Body Example**:
```jsonc
{
  "name": "Updated Home",   // Optional: New unique name for the household
  "active": true            // Optional: Set household active status
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Household updated successfully.         |
| 400  | Bad Request          | New name already exists or invalid input. |
| 403  | Forbidden            | User not authorized to update this household. |
| 404  | Not Found            | Household not found.                    |

### 3. Upload Household Image

- **Method and Path**: `POST /households/image/`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Uploads or updates an image for the selected household. The request must include a file in a multipart form-data format.

**Request Body**: Multipart form-data with an image file (e.g., `image` field with a file upload).

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Image uploaded successfully.            |
| 403  | Forbidden            | User not authorized to update this household. |
| 404  | Not Found            | Household not found.                    |

### 4. Delete Household Image

- **Method and Path**: `DELETE /households/image/`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes the image associated with the selected household.

**Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Image deleted successfully.             |
| 400  | Bad Request          | No image exists to delete.              |
| 403  | Forbidden            | User not authorized to update this household. |
| 404  | Not Found            | Household not found.                    |

### 5. Delete a Household

- **Method and Path**: `DELETE /households/{household_id}`
- **Authentication**: Requires the user to be logged in.
- **Description**: Deletes a specific household by its ID. Only members of the household can perform this action.

**Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 204  | No Content           | Household deleted successfully.         |
| 403  | Forbidden            | User not authorized to delete this household. |
| 404  | Not Found            | Household not found.                    |

### 6. Search Households

- **Method and Path**: `POST /households/search/`
- **Authentication**: Requires the user to be logged in.
- **Description**: Searches for households the user is a member of, using filters like ID, name, or active status. Returns all households if no filters are provided.

**Request Body Example**:
```jsonc
{
  "id": 1,          // Optional: Search by specific household ID
  "name": "Home",   // Optional: Search by household name
  "active": true    // Optional: Filter by active status
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 200  | OK                   | Households retrieved successfully.      |
| 404  | Not Found            | Specific household ID not found.        |

### 7. Join a Household

- **Method and Path**: `POST /households/join/{household_id}`
- **Authentication**: Requires the user to be logged in.
- **Description**: Allows the user to join a household by its ID.

**Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 201  | Created              | User joined household successfully.     |
| 400  | Bad Request          | User already in the household.          |
| 404  | Not Found            | Household not found.                    |

### 8. Add Member to Household

- **Method and Path**: `POST /households/members/`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Adds a member to the selected household by their ID.

**Request Body Example**:
```jsonc
{
  "member_id": 2    // Required: ID of the member to add
}
```

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 201  | Created              | Member added successfully.              |
| 400  | Bad Request          | Member already in the household.        |
| 404  | Not Found            | Household or member not found.          |

### 9. Leave a Household

- **Method and Path**: `DELETE /households/members/me`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes the current user from the selected household.

**Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 204  | No Content           | User removed successfully.              |
| 403  | Forbidden            | User not authorized to leave this household. |
| 404  | Not Found            | Household not found.                    |

### 10. Remove Member from Household

- **Method and Path**: `DELETE /households/members/{member_id}`
- **Authentication**: Requires the user to be logged in and have a household selected.
- **Description**: Removes a specific member from the selected household by their ID.

**Request Body**: No request body needed.

**Response Codes**:
| Code | Name                  | Description                              |
|------|-----------------------|------------------------------------------|
| 204  | No Content           | Member removed successfully.            |
| 400  | Bad Request          | Member not in the household.            |
| 403  | Forbidden            | User not authorized to remove members.  |
| 404  | Not Found            | Household or member not found.          |

## Error Handling

When using the Households API, you may encounter errors. Here are common issues and how to address them:

- **400 Bad Request**: This often occurs due to invalid input, such as a duplicate household name or missing required fields. Double-check your request data for accuracy.
- **403 Forbidden**: This indicates you lack permission to perform the action. Ensure you are a member of the household or have the necessary access rights.
- **404 Not Found**: The requested household or member does not exist. Verify the IDs or names used in your request.
- **Troubleshooting**: If an error persists, review the error message for specific details. Ensure you are authenticated and targeting the correct household. For further assistance, contact support with the error code and request details.

## Tips and Tricks

- **Household Naming**: Use unique and descriptive names for households to avoid conflicts and make them easy to identify during searches.
- **Search Efficiently**: When searching for households, use specific filters like `id` to quickly retrieve a single result instead of a list.
- **Member Management**: Regularly review household members to ensure only authorized users have access, and remove inactive members as needed.
- **Image Uploads**: Ensure images are appropriately sized (under 5MB recommended) to avoid upload issues. Use common formats like JPEG or PNG for compatibility.
- **Batch Actions**: If managing multiple households or members, consider scripting repetitive tasks using API calls to save time.