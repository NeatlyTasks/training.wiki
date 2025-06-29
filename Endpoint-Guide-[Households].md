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

The Households endpoint enables users to manage household groups for collaboration and organization, such as creating shared spaces for family or team activities. This feature supports adding members, updating details, and handling associated data like images, promoting efficient group management.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household

- Description: Creates a new household with a unique name. The authenticated user is automatically added as a member.
- Authentication: Requires the user to be logged in.
- HTTP method and path:
  ```http
  POST /households
  ```
- Request body example:
  ```jsonc
  {
    "name": "Family Home"  // Required: string, must be at least 1 character long and unique
  }
  ```
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Household created successfully |
  | 400  | Bad Request| Household name already exists |

### 2. Update Household

- Description: Updates the name or active status of the currently selected household.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  PUT /households
  ```
- Request body example:
  ```jsonc
  {
    "name":  "New Name",       // Optional: string, must be at least 1 character long
    "active": true             // Optional: boolean, indicates whether the household is active
  }
  ```
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Household updated successfully |
  | 400  | Bad Request| New household name already exists or invalid data |
  | 403  | Forbidden  | Not authorized to update this household |
  | 404  | Not Found  | Household not found |

### 3. Upload Household Image

- Description: Uploads or updates an image for the currently selected household.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  POST /households/image/
  ```
- Request body: Expects a multipart/form-data request with a file field named "file". No JSON body is needed, as the request handles file uploads directly.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Image uploaded successfully |
  | 403  | Forbidden  | Not authorized to update this household |
  | 404  | Not Found  | Household not found |

### 4. Delete Household Image

- Description: Deletes the image associated with the currently selected household.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  DELETE /households/image/
  ```
- Request body: None. No request body is required for this endpoint.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | Image deleted successfully |
  | 400  | Bad Request| No image exists for the household |
  | 403  | Forbidden  | Not authorized to delete this household image |
  | 404  | Not Found  | Household not found |

### 5. Delete Household

- Description: Deletes a specified household by ID, if the user is a member.
- Authentication: Requires the user to be logged in.
- HTTP method and path:
  ```http
  DELETE /households/{household_id}
  ```
- Request body: None. No request body is required for this endpoint.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Household deleted successfully |
  | 403  | Forbidden  | Not authorized to delete this household |
  | 404  | Not Found  | Household not found |

### 6. Search Households

- Description: Searches for households that the user is a member of, using optional filters such as ID, name, or active status.
- Authentication: Requires the user to be logged in.
- HTTP method and path:
  ```http
  POST /households/search/
  ```
- Request body example:
  ```jsonc
  {
    "id":     123,               // Optional: positive integer, filters by household ID
    "name":   "Home",            // Optional: string, filters by household name
    "active": true               // Optional: boolean, filters by active status
  }
  ```
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 200  | OK         | List of households matching the search criteria |
  | 404  | Not Found  | Household not found if searching by specific ID |

### 7. Join Household

- Description: Allows the current user to join a specified household by ID.
- Authentication: Requires the user to be logged in.
- HTTP method and path:
  ```http
  POST /households/join/{household_id}
  ```
- Request body: None. No request body is required for this endpoint.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Member joined the household successfully |
  | 400  | Bad Request| Member is already in the household |
  | 404  | Not Found  | Household or member not found |

### 8. Add Member to Household

- Description: Adds a specified member to the currently selected household by member ID. If no member ID is provided, it may result in an error.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  POST /households/members/
  ```
- Request body example:
  ```jsonc
  {
    "member_id": 456            // Optional: positive integer, ID of the member to add
  }
  ```
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 201  | Created    | Member added to household successfully |
  | 400  | Bad Request| Member is already in the household |
  | 404  | Not Found  | Household or member not found |

### 9. Leave Household

- Description: Removes the current user from the currently selected household.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  DELETE /households/members/me
  ```
- Request body: None. No request body is required for this endpoint.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Member removed from household successfully |
  | 403  | Forbidden  | Not authorized to remove members from this household |
  | 404  | Not Found  | Household or member not found |

### 10. Remove Member from Household

- Description: Removes a specified member by ID from the currently selected household.
- Authentication: Requires the user to be logged in and have a household selected.
- HTTP method and path:
  ```http
  DELETE /households/members/{member_id}
  ```
- Request body: None. No request body is required for this endpoint.
- HTTP responses:

  | Code | Name       | Description |
  |------|------------|-------------|
  | 204  | No Content | Member removed from household successfully |
  | 400  | Bad Request| Member is not in the household |
  | 403  | Forbidden  | Not authorized to remove members from this household |
  | 404  | Not Found  | Household or member not found |

## Error Handling

Common errors when using the Households endpoint include authentication issues, invalid input, and resource not found scenarios. Here are some typical error codes and troubleshooting steps:

- **400 Bad Request**: Occurs when input data is invalid, such as a duplicate household name or missing required fields. To troubleshoot, verify that all required fields are provided and that data adheres to constraints (e.g., string length or uniqueness).
- **403 Forbidden**: Indicates a lack of permission, often because the user is not a member of the household or not authorized for the action. Ensure the user is logged in, has a household selected where required, and is part of the relevant household.
- **404 Not Found**: Happens when a specified resource, such as a household or member ID, does not exist. Check that the IDs are correct and that the resource has not been deleted.
- **General Troubleshooting**: Always confirm authentication status first. For endpoints requiring a selected household, ensure one is set. Review request bodies for completeness and use the search endpoint to verify existing resources before performing actions.

## Tips and Tricks

- Use the search endpoint to list all households you are part of before creating or joining new ones, helping to avoid duplicates.
- When updating households, only include fields that need to change to minimize errors and improve efficiency.
- For image-related endpoints, ensure files are of appropriate types (e.g., image formats) to avoid upload failures.
- After actions like joining or leaving a household, be aware that the session might be updated; refresh your authentication if necessary.
- Best practice is to handle potential errors gracefully in your application, such as by catching 4xx responses and providing user-friendly messages.