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

The Households endpoint allows users to manage household groups within the Neatly backend API. This feature enables the creation, updating, and deletion of households, as well as managing members and associated data like images. Benefits include facilitating collaboration among users, organizing shared resources, and maintaining group-specific settings.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

This section details the available endpoints for interacting with households. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Household

- **Description**: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body**: A JSON object is required. The example below includes all possible attributes based on the schema.
  ```jsonc
  {
    "name": "Family Home"  // Required: String, minimum length of 1
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 201  | Created         | Household was successfully created. |
  | 400  | Bad Request     | The household name already exists or invalid input was provided. |

### 2. Update Household

- **Description**: Updates the details of an existing household, such as its name or active status. Only the provided fields are changed, and the update applies to the currently selected household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body**: A JSON object is required. The example below includes all possible attributes based on the schema, with some fields optional.
  ```jsonc
  {
    "name":  "Updated Name",  // Required: String, minimum length of 1
    "active": true            // Optional: Boolean, indicates if the household is active
  }
  ```
  Note: While the schema defines "name" as required, only provided fields are updated in practice.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Household was successfully updated. |
  | 400  | Bad Request     | The new household name is already taken or invalid input. |
  | 403  | Forbidden       | The user is not authorized to update this household. |
  | 404  | Not Found       | The household was not found. |

### 3. Upload Household Image

- **Description**: Uploads or updates an image for the currently selected household. The image is associated with the household for display purposes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image/
  ```
- **Request Body**: No JSON body is used. Instead, send a multipart/form-data request with a file field containing the image to upload. This is necessary for handling file uploads.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Image was successfully uploaded or updated. |
  | 403  | Forbidden       | The user is not authorized to update this household. |
  | 404  | Not Found       | The household was not found. |

### 4. Delete Household Image

- **Description**: Deletes the image associated with the currently selected household, if one exists.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image/
  ```
- **Request Body**: No request body is needed, as this endpoint does not require any input data.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | Image was successfully deleted. |
  | 400  | Bad Request     | No image exists to delete. |
  | 403  | Forbidden       | The user is not authorized to delete the image. |
  | 404  | Not Found       | The household was not found. |

### 5. Delete Household

- **Description**: Deletes a specified household by its ID. This action removes the household and its associations.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | Household was successfully deleted. |
  | 403  | Forbidden       | The user is not authorized to delete this household. |
  | 404  | Not Found       | The household was not found. |

### 6. Search Households

- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status. If no filters are provided, it returns all households the user belongs to.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search/
  ```
- **Request Body**: A JSON object is optional. The example below includes all possible attributes based on the schema.
  ```jsonc
  {
    "id":     123,            // Optional: Positive integer, filters by household ID
    "name":   "Search Term",  // Optional: String, minimum length of 1, filters by household name
    "active": true            // Optional: Boolean, filters by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 200  | OK              | List of households matching the search criteria. |
  | 404  | Not Found       | A specific household ID was searched and not found. |

### 7. Join Household

- **Description**: Allows the authenticated user to join a specified household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request Body**: No request body is needed, as the household ID is provided in the URL path and the endpoint operates on the current user.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 201  | Created         | User successfully joined the household. |
  | 400  | Bad Request     | The user is already a member of the household. |
  | 404  | Not Found       | The household or user was not found. |

### 8. Add Member to Household

- **Description**: Adds a member to the currently selected household, either by specifying a member ID or defaulting to adding another user if an ID is provided.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/
  ```
- **Request Body**: A JSON object is optional. The example below includes all possible attributes based on the schema.
  ```jsonc
  {
    "member_id": 456  // Optional: Positive integer, ID of the member to add; if omitted, may default to current user behavior in some contexts
  }
  ```
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 201  | Created         | Member was successfully added to the household. |
  | 400  | Bad Request     | The member is already in the household or invalid input. |
  | 404  | Not Found       | The household or member was not found. |

### 9. Leave Household

- **Description**: Allows the authenticated user to remove themselves from the currently selected household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed, as this endpoint operates on the current user and selected household.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | User successfully left the household. |
  | 403  | Forbidden       | The user is not authorized to leave or not a member. |
  | 404  | Not Found       | The household or user was not found. |

### 10. Remove Member from Household

- **Description**: Removes a specified member from the currently selected household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name            | Description |
  |------|-----------------|-------------|
  | 204  | No Content      | Member was successfully removed from the household. |
  | 400  | Bad Request     | The member is not in the household. |
  | 403  | Forbidden       | The user is not authorized to remove members. |
  | 404  | Not Found       | The household or member was not found. |

## Error Handling

When using the Households endpoints, common errors may occur due to authentication issues, invalid input, or resource not found. Here are some frequent HTTP error codes and troubleshooting steps:

- **400 Bad Request**: This indicates invalid input, such as a duplicate household name or missing required fields. Ensure all required data is provided and meets the specified constraints (e.g., string length). Check the request body for accuracy.
  
- **403 Forbidden**: This means the user lacks permission, often because they are not a member of the household or not authenticated properly. Verify that the user is logged in and has the necessary access. Refer to the Security Guide for authentication verification.

- **404 Not Found**: This occurs when the specified household or member does not exist. Confirm that the IDs or names used in the request are correct and that the resources have not been deleted.

In general, always check the response body for detailed error messages, which provide specific reasons for the failure. If errors persist, ensure that the API request is formed correctly and that any dependencies, like having a household selected, are met.

## Tips and Tricks

To make the most of the Households endpoints, consider the following best practices:

- **Use Descriptive Names**: When creating or updating households, choose clear and unique names to avoid conflicts and improve usability.
  
- **Handle Optional Fields**: For endpoints with optional request body fields, only include the fields you want to update or filter by. This reduces unnecessary data in requests.

- **Manage Household Selection**: Ensure a household is selected when required, as some endpoints depend on this context. This can help streamline operations within a specific household.

- **Image Uploads**: When uploading images, use appropriate file formats (e.g., JPEG, PNG) and keep file sizes reasonable to avoid potential issues with upload failures.

- **Search Efficiently**: Leverage the search endpoint with specific filters to retrieve targeted results, which can improve performance and reduce data transfer.

- **Error Prevention**: Always validate input data client-side before sending requests to minimize 400 errors. For endpoints involving members, confirm relationships (e.g., membership) beforehand if possible.