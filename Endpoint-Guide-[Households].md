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

The Households endpoint enables users to manage household entities in the Neatly backend API. This includes creating, updating, deleting, and searching households, as well as handling member management and image uploads. By organizing data within households, users can maintain structured and contextual information. All endpoints require authentication; refer to the [Authentication Guide] for details on how to authenticate requests.

## Endpoints

This section details the available endpoints for household management. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body (if applicable), and possible HTTP responses.

### 1. Create Household

- **Description**: Allows an authenticated user to create a new household with a unique name. The user is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households
  ```
- **Request body**: The request body must be in JSON format. Example:
  ```jsonc
  {
    "name": "Family Home"  // Required: The name of the household. Must be unique and at least 1 character long.
  }
  ```
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Household was successfully created. |
  | 400  | Bad Request | Household name already exists. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 2. Update Household

- **Description**: Allows a member of the currently selected household to update its name or active status.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  PUT /households
  ```
- **Request body**: The request body must be in JSON format. Fields are optional, and only provided fields are updated. Example:
  ```jsonc
  {
    "name":   "New Household Name",  // Optional: The new name of the household. Must be unique and at least 1 character long if provided.
    "active": true                   // Optional: Boolean indicating whether the household is active.
  }
  ```
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Household was successfully updated. |
  | 400  | Bad Request | New household name already exists or invalid input. |
  | 403  | Forbidden  | User is not authorized to update this household. |
  | 404  | Not Found  | Household not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 3. Upload Household Image

- **Description**: Allows a member of the currently selected household to upload or update an image for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/image
  ```
- **Request body**: No JSON request body is used. The request should be sent with multipart/form-data containing a field named "file" with the image file to upload.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Image was successfully uploaded and household updated. |
  | 403  | Forbidden  | User is not authorized to update this household. |
  | 404  | Not Found  | Household not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 4. Delete Household Image

- **Description**: Allows a member of the currently selected household to delete the household's image.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/image
  ```
- **Request body**: No request body is needed as the endpoint operates on the selected household context.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Image was successfully deleted and household updated. |
  | 400  | Bad Request | No image exists to delete. |
  | 403  | Forbidden  | User is not authorized to delete this household's image. |
  | 404  | Not Found  | Household not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 5. Delete Household

- **Description**: Allows a member of a household to delete it entirely by specifying the household ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request body**: No request body is needed as the household ID is provided in the URL path.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Household was successfully deleted. |
  | 403  | Forbidden  | User is not authorized to delete this household. |
  | 404  | Not Found  | Household not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 6. Search Households

- **Description**: Allows an authenticated user to search for households they are a member of using optional filters such as ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households/search
  ```
- **Request body**: The request body must be in JSON format. All fields are optional. Example:
  ```jsonc
  {
    "id":     123,               // Optional: The ID of the household to search for.
    "name":   "Search Name",     // Optional: The name of the household to search for. Must be at least 1 character long if provided.
    "active": true               // Optional: Boolean filter for active status.
  }
  ```
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Households matching the search criteria were successfully returned. |
  | 404  | Not Found  | Specified household ID was not found (if ID filter is used). |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 7. Join Household

- **Description**: Allows an authenticated user to join a household by specifying the household ID. The current user is added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP method and path**:
  ```http
  POST /households/join/{household_id}
  ```
- **Request body**: No request body is needed as the endpoint adds the current authenticated user.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | User was successfully added to the household. |
  | 400  | Bad Request | User is already a member of the household. |
  | 404  | Not Found  | Household not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 8. Add Member to Household

- **Description**: Allows a member of the currently selected household to add another member by specifying a member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  POST /households/members
  ```
- **Request body**: The request body must be in JSON format. The member ID is optional; if not provided, it may default to behavior defined in the API. Example:
  ```jsonc
  {
    "member_id": 456  // Optional: The ID of the member to add to the household.
  }
  ```
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Member was successfully added to the household. |
  | 400  | Bad Request | Member is already in the household or invalid input. |
  | 403  | Forbidden  | User is not authorized to add members to this household. |
  | 404  | Not Found  | Household or member not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 9. Leave Household

- **Description**: Allows a member of the currently selected household to remove themselves from the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/members/me
  ```
- **Request body**: No request body is needed as the endpoint operates on the current authenticated user and selected household.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | User was successfully removed from the household. |
  | 403  | Forbidden  | User is not authorized to leave this household (e.g., not a member). |
  | 404  | Not Found  | Household or member not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

### 10. Remove Member from Household

- **Description**: Allows a member of the currently selected household to remove another member by specifying the member ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP method and path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request body**: No request body is needed as the member ID is provided in the URL path.
- **Responses**:
  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Member was successfully removed from the household. |
  | 400  | Bad Request | Member is not in the household. |
  | 403  | Forbidden  | User is not authorized to remove members from this household. |
  | 404  | Not Found  | Household or member not found. |
  | 401  | Unauthorized | Authentication failed or not provided. |

## Error Handling

Common errors when using the Households endpoints include HTTP status codes such as 400 Bad Request for invalid input (e.g., duplicate names or missing required fields), 403 Forbidden if the user lacks permission (e.g., not a household member), 404 Not Found if the specified resource does not exist, and 401 Unauthorized if authentication is missing or invalid. To troubleshoot, ensure you are properly authenticated by following the Authentication Guide, verify that all request data conforms to the schema (e.g., unique names, valid IDs), and confirm that the user is a member of the household for actions requiring membership. Check server responses for detailed error messages to identify the issue.

## Tips and Tricks

When using the Households endpoints, consider the following best practices: always provide unique names when creating households to avoid conflicts; use the search endpoint to list households you are part of before performing updates or deletions; handle potential cookie updates in your client after actions like joining or leaving a household, as the access token may change; for image uploads, ensure the file is in a supported image format and size to prevent upload failures; and test requests with optional fields to understand how the API handles partial updates. Monitoring response codes can help debug issues efficiently.