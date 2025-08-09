## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create Household](#1-create-household)
  - [2. Get Active Household](#2-get-active-household)
  - [3. Update Household](#3-update-household)
  - [4. Delete Household](#4-delete-household)
  - [5. Upload Household Image](#5-upload-household-image)
  - [6. Delete Household Image](#6-delete-household-image)
  - [7. Search Households](#7-search-households)
  - [8. Leave Household](#8-leave-household)
  - [9. Remove Member from Household](#9-remove-member-from-household)
  - [10. Add Managed Member to Household](#10-add-managed-member-to-household)
  - [11. Generate Invite Code](#11-generate-invite-code)
  - [12. List Invite Codes](#12-list-invite-codes)
  - [13. Redeem Association Invite Code](#13-redeem-association-invite-code)
  - [14. Redeem Member Invite Code](#14-redeem-member-invite-code)
  - [15. Edit Invite Code](#15-edit-invite-code)
  - [16. Delete Invite Code](#16-delete-invite-code)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Households API based on the last three commits affecting relevant files. Changes are presented in reverse chronological order, focusing on user impacts.

- **August 08, 2025**:
  - Updated cookie handling to use environment-specific settings for security, ensuring better protection in production without altering API behavior.
  - Changed image URL construction in responses to a simplified format, maintaining compatibility with existing URL structures.

- **August 08, 2025**:
  - Simplified the method for generating image URLs in household responses, which should not affect functionality but improves internal efficiency.

- **August 03, 2025**:
  - **Breaking Change:** Modified several endpoint paths to include trailing slashes (e.g., /members/me/ instead of /members/me). This requires updates to API clients to avoid 404 errors.
  - Added or updated endpoints for invite code management, including generation, listing, redemption, editing, and deletion, enhancing household association and member joining capabilities.

## Overview
The Households endpoint allows users to manage shared groups for organizing data, members, and activities. This feature supports collaboration by enabling household creation, member management, and data sharing, improving organization and accessibility for group-based tasks.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details all available endpoints for the Households API. Each endpoint is listed with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create Household
- **Description**: Creates a new household with a unique name and automatically adds the authenticated user as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name": "Family Home"  // Required: The name of the household, must be unique and at least 1 character long
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 201  | Created               | Household created successfully |
  | 400  | Bad Request           | Household name already exists or invalid input |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |

### 2. Get Active Household
- **Description**: Retrieves the details of the currently active household based on the user's session.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/active
  ```
- **Request Body**: No request body is needed, as this endpoint uses session data.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Household details returned |
  | 404  | Not Found             | Active household not found |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |

### 3. Update Household
- **Description**: Updates the name or active status of the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/active
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "name":   "Updated Home"  // Optional: New name for the household, must be unique if provided
    "active": true            // Optional: Whether the household is active
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Household updated successfully |
  | 400  | Bad Request           | New name already exists or invalid input |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household not found |

### 4. Delete Household
- **Description**: Deletes the active household and its associations.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/active
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | Household deleted successfully |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household not found |

### 5. Upload Household Image
- **Description**: Uploads or updates an image for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/image
  ```
- **Request Body Example** (Multipart Form Data): Use a file upload mechanism; the body contains a file field named "file".
  ```jsonc
  // Request body is multipart/form-data, not JSON. Include a file part with the image.
  // Example attribute:
  // - file: (binary file) // Required: The image file to upload, typically an image format like JPEG or PNG
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Image uploaded and household updated |
  | 400  | Bad Request           | Invalid file or no image exists to delete |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household not found |

### 6. Delete Household Image
- **Description**: Removes the image associated with the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/image
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Image deleted and household updated |
  | 400  | Bad Request           | No image exists to delete |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household not found |

### 7. Search Households
- **Description**: Searches for households that the authenticated user is a member of, using optional filters like ID, name, or active status.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/search
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "id":     123          // Optional: Household ID to search for a specific household
    "name":   "Home"       // Optional: Household name to filter results
    "active": true         // Optional: Filter by active status
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | List of matching households returned |
  | 400  | Bad Request           | Invalid search parameters |
  | 401  | Unauthorized          | Authentication failed |
  | 404  | Not Found             | Household not found if searching by ID |

### 8. Leave Household
- **Description**: Removes the authenticated user from the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/me
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | User removed from household successfully |
  | 400  | Bad Request           | User not in the household |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household or member not found |

### 9. Remove Member from Household
- **Description**: Removes a specified member from the active household by their ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/members/{member_id}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | Member removed successfully |
  | 400  | Bad Request           | Member not in the household |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household or member not found |

### 10. Add Managed Member to Household
- **Description**: Adds a member managed by the authenticated user to the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/members/{managed_member_id}
  ```
- **Request Body**: No request body is needed, as the member ID is in the path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 201  | Created               | Member added successfully |
  | 400  | Bad Request           | Member already in household |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized or not a manager |
  | 404  | Not Found             | Household or managed member not found |

### 11. Generate Invite Code
- **Description**: Generates an invite code for associating households or adding members, with a specified type.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/invite-code/{invite_type}
  ```
- **Request Body**: No request body is needed, as the invite type is in the path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Invite code generated |
  | 400  | Bad Request           | Invalid invite type |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |

### 12. List Invite Codes
- **Description**: Lists all invite codes of a specified type for the active household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  GET /households/invite-codes/{invite_type}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | List of invite codes returned |
  | 400  | Bad Request           | Invalid invite type |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |

### 13. Redeem Association Invite Code
- **Description**: Redeems an invite code to associate two households.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /households/associate/{code}
  ```
- **Request Body**: No request body is needed, as the code is in the path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Households associated successfully |
  | 400  | Bad Request           | Invalid or expired code, or self-association attempt |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Household not found |

### 14. Redeem Member Invite Code
- **Description**: Redeems an invite code to join a household as a member.
- **Authentication**: Requires the user to be logged in.
- **HTTP Method and Path**:
  ```http
  POST /households/join/{code}
  ```
- **Request Body**: No request body is needed, as the code is in the path.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Joined household successfully |
  | 400  | Bad Request           | Invalid or expired code, or already a member |
  | 401  | Unauthorized          | Authentication failed |
  | 404  | Not Found             | Household not found |

### 15. Edit Invite Code
- **Description**: Updates the expiration or used status of an existing invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /households/invite-code/{code}
  ```
- **Request Body Example** (JSON):
  ```jsonc
  {
    "expires_at": "2025-09-01T00:00:00Z",  // Optional: New expiration datetime in ISO format
    "used":       false                    // Optional: New used status (boolean)
  }
  ```
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 200  | OK                    | Invite code updated successfully |
  | 400  | Bad Request           | Invalid update parameters |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Invite code not found |

### 16. Delete Invite Code
- **Description**: Deletes a specified invite code.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /households/invite-code/{code}
  ```
- **Request Body**: No request body is needed.
- **HTTP Responses**:
  | Code | Name                  | Description |
  |------|-----------------------|-------------|
  | 204  | No Content            | Invite code deleted successfully |
  | 401  | Unauthorized          | Authentication failed |
  | 403  | Forbidden             | User not authorized |
  | 404  | Not Found             | Invite code not found |

## Error Handling
Common errors when using the Households API include authentication failures, authorization issues, and data conflicts. Here are troubleshooting steps:
- **401 Unauthorized**: Ensure the user is logged in and the access token is valid. Check the security guide for token refresh or re-authentication.
- **403 Forbidden**: Verify the user is a member of the household or has the necessary permissions (e.g., manager status for adding members). Review household membership.
- **404 Not Found**: Confirm the household ID or invite code exists. Use the search endpoint to list available households.
- **400 Bad Request**: Check for invalid input, such as duplicate names or expired codes. Validate request bodies against the schema and ensure paths are correctly formatted with trailing slashes if required.
- For network errors, inspect API responses for detailed error messages and retry requests if transient issues are suspected.

## Tips and Tricks
- Use the search endpoint to efficiently query households without needing to fetch all data; provide filters to narrow results.
- When managing invite codes, generate codes with appropriate expiration times to maintain security and avoid stale invitations.
- Handle household selection carefully, as many endpoints require an active household; ensure users select a household before performing actions.
- For image uploads, use standard image formats (e.g., JPEG, PNG) to avoid compatibility issues.
- Monitor for breaking changes in endpoint paths and update client applications accordingly to prevent errors.