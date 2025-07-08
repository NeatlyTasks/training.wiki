## Table of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Update Household](#2-update-household)
  - [3. Upload Household Image](#3-upload-household-image)
  - [4. Delete Household Image](#4-delete-household-image)
  - [5. Delete Household](#5-delete-household)
  - [6. Search Households](#6-search-households)
  - [7. Leave Household](#7-leave-household)
  - [8. Remove Member from Household](#8-remove-member-from-household)
  - [9. Generate Invite Code](#9-generate-invite-code)
  - [10. List Invite Codes](#10-list-invite-codes)
  - [11. Redeem Association Invite Code](#11-redeem-association-invite-code)
  - [12. Redeem Member Invite Code](#12-redeem-member-invite-code)
  - [13. Edit Invite Code](#13-edit-invite-code)
  - [14. Delete Invite Code](#14-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Overview
The Households endpoint allows users to manage household entities in the Neatly backend API. This includes creating, updating, deleting, and searching households, as well as handling member management and invite codes for collaboration. Using this endpoint helps organize shared resources and group activities efficiently, ensuring secure and controlled access to household data.

For authentication details, see the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints

### 1. Create Household
- **Description**: Creates a new household with a unique name. The user creating the household is automatically added as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example**:
  A JSON object is required. Below is an example with all possible attributes:
  ```jsonc
  {
    "name": "Family Home"  // Required: The name of the household, must be unique and at least 1 character long.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Household created successfully. |
  | 400  | Bad Request   | Household name already exists or invalid input. |
  | 401  | Unauthorized  | Authentication failed. |

### 2. Update Household
- **Description**: Updates an existing household's name or active status. Only the fields provided in the request are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households
  ```
- **Request Body Example**:
  A JSON object is optional, but if provided, it can include the following attributes:
  ```jsonc
  {
    "name":   "Updated Name",       // Optional: The new name of the household, must be unique and at least 1 character long if provided.
    "active": true                  // Optional: A boolean indicating whether the household is active.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Household updated successfully. |
  | 400  | Bad Request   | New household name already exists or invalid input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 3. Upload Household Image
- **Description**: Uploads or updates an image for the household, such as a profile picture.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example**:
  No JSON body is used. Instead, send a multipart/form-data request with a file. The request should include a field named "file" containing the image file. No additional attributes are required.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image uploaded successfully. |
  | 400  | Bad Request   | Invalid file or input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to update this household. |
  | 404  | Not Found     | Household not found. |

### 4. Delete Household Image
- **Description**: Deletes the image associated with the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body Example**:
  No request body is needed, as the endpoint operates on the currently selected household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Image deleted successfully. |
  | 400  | Bad Request   | No image exists to delete. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to delete this household image. |
  | 404  | Not Found     | Household not found. |

### 5. Delete Household
- **Description**: Deletes an entire household by its ID.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  DELETE /households/{household_id}
  ```
- **Request Body Example**:
  No request body is needed, as the household ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Household deleted successfully. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to delete this household. |
  | 404  | Not Found     | Household not found. |

### 6. Search Households
- **Description**: Searches for households that the user is a member of, using optional filters like ID, name, or active status. If no filters are provided, it returns all households the user belongs to.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example**:
  A JSON object is optional. Below is an example with all possible attributes:
  ```jsonc
  {
    "id":     123,                  // Optional: The ID of the household to search for (positive integer).
    "name":   "Search Name",        // Optional: The name of the household to search for, must be at least 1 character long if provided.
    "active": true                  // Optional: A boolean filter for active status.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households found and returned. |
  | 400  | Bad Request   | Invalid search criteria. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Specific household ID not found. |

### 7. Leave Household
- **Description**: Removes the current user from the household they are currently associated with.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body Example**:
  No request body is needed, as the endpoint operates on the current user and selected household.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | User left the household successfully. |
  | 400  | Bad Request   | User is not in the household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to leave this household. |
  | 404  | Not Found     | Household or member not found. |

### 8. Remove Member from Household
- **Description**: Removes a specified member from the household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body Example**:
  No request body is needed, as the member ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Member removed successfully. |
  | 400  | Bad Request   | Member is not in the household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to remove members from this household. |
  | 404  | Not Found     | Household or member not found. |

### 9. Generate Invite Code
- **Description**: Generates an invite code for associating households or inviting new members, specified by type (e.g., association or member).
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body Example**:
  No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code generated successfully. |
  | 400  | Bad Request   | Invalid invite type or other input error. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to generate invite codes for this household. |

### 10. List Invite Codes
- **Description**: Retrieves a list of invite codes for the household, filtered by type (e.g., association or member).
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body Example**:
  No request body is needed, as the invite type is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List of invite codes returned. |
  | 400  | Bad Request   | Invalid invite type. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to view invite codes for this household. |
  | 404  | Not Found     | Household not found. |

### 11. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate the current household with another household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body Example**:
  No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Households associated successfully. |
  | 400  | Bad Request   | Invalid or expired invite code, or attempting to associate with own household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to redeem this invite code. |
  | 404  | Not Found     | Inviting household not found. |

### 12. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body Example**:
  No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Joined household successfully. |
  | 400  | Bad Request   | Invalid or expired invite code, or user already in household. |
  | 401  | Unauthorized  | Authentication failed. |
  | 404  | Not Found     | Household not found. |

### 13. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example**:
  A JSON object is optional. Below is an example with all possible attributes:
  ```jsonc
  {
    "expires_at": "2023-12-31T23:59:59Z",  // Optional: The new expiration datetime in ISO 8601 format.
    "used":       false                    // Optional: A boolean indicating whether the code is used.
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Invite code updated successfully. |
  | 400  | Bad Request   | Invalid input for expiration or used status. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to edit this invite code. |
  | 404  | Not Found     | Invite code not found. |

### 14. Delete Invite Code
- **Description**: Deletes a specified invite code for the household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body Example**:
  No request body is needed, as the invite code is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Invite code deleted successfully. |
  | 400  | Bad Request   | Invalid input. |
  | 401  | Unauthorized  | Authentication failed. |
  | 403  | Forbidden     | User is not authorized to delete this invite code. |
  | 404  | Not Found     | Invite code not found. |

## Error Handling
- **Authentication Errors (401 Unauthorized)**: Occur when the user is not logged in. Ensure you are authenticated by following the steps in the [Security Guide](Endpoint-Guide-[Security]). Check for expired or invalid sessions and re-authenticate.
- **Authorization Errors (403 Forbidden)**: Happen when the user lacks permission, such as not being a household member. Verify your household selection and user role before making requests.
- **Not Found Errors (404 Not Found)**: Raised when the specified household, member, or invite code does not exist. Double-check IDs and paths for typos or use search endpoints to confirm existence.
- **Bad Request Errors (400 Bad Request)**: Result from invalid input, such as duplicate names or expired codes. Validate your request data against the schema and constraints before sending.
- **General Troubleshooting**: Always review response details for specific error messages. Use the search endpoint to list available resources and ensure all required fields are provided in requests.

## Tips and Tricks
- Use the search endpoint to efficiently query households without needing to know exact IDs, especially when filtering by name or status.
- When creating or updating households, choose unique names to avoid conflicts and ensure smooth operations.
- Handle invite codes securely by setting appropriate expiration times and monitoring their usage to prevent unauthorized access.
- For file uploads, ensure the file is in a supported image format and size to avoid bad request errors.
- Regularly check for authentication issues by testing endpoints with valid login credentials first.
- When removing members or leaving households, confirm the action in a non-production environment to avoid accidental data loss.