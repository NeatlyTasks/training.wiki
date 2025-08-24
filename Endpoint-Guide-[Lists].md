## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search Lists](#4-search-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Sort List Items](#6-sort-list-items)
  - [7. Search List Items](#7-search-list-items)
  - [8. Update a List Item](#8-update-a-list-item)
  - [9. Delete a List Item](#9-delete-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Lists API based on the last three commits that affected relevant files. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **August 9, 2025**:
  - Added support for automatic sort order handling when creating list items, based on the list's configuration.
  - Enhanced the sort list items endpoint to enforce manual sorting mode after updates.
  - Improved search functionality for list items with dynamic sorting options.
  - **Breaking Change:** Added a new `sort_ascending` field to list schemas; frontend must update requests and responses to include or handle this boolean field for correct sorting behavior.
- **August 8, 2025**:
  - Introduced new endpoints for sorting and searching list items, allowing more granular control over item ordering and filtering.
  - Updated the search lists endpoint to streamline household-based queries.
  - **Breaking Change:** New endpoints added; frontend implementations must be updated to utilize the `/items/sort/` and `/items/search/` paths for list item management.
- **August 3, 2025**:
  - Standardized endpoint paths by adding trailing slashes (e.g., `/list/{list_id}/`).
  - **Breaking Change:** Path changes may affect existing API calls; frontend should ensure all requests use the updated paths with trailing slashes to avoid 404 errors.

## Overview
The Lists API enables users to manage shared lists and their items within a household context, facilitating collaboration on tasks, shopping, or other group activities. It provides endpoints for creating, updating, deleting, and searching lists and items, helping users organize information efficiently.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Lists API. All endpoints require proper authentication and are part of the `/list` path prefix.

### 1. Create a List
- **Description**: Creates a new list associated with the user's household. The list includes details like title and optional attributes.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":            "Shopping List",          // Required: String, minimum length of 1 character
    "private":          false,                    // Optional: Boolean, defaults to false
    "item_sort_order":  "ALPHABETICAL",           // Optional: Enum string, defaults to "ALPHABETICAL"
    "insert_new_items": "TOP",                    // Optional: Enum string, defaults to "TOP"
    "description":      "List for weekly shopping",// Optional: String, minimum length of 1 character
    "passcode":         null,                     // Optional: String, minimum length of 1 character (for private access)
    "categories":       ["Food", "Electronics"],  // Optional: Array of strings
    "sort_ascending":   true                      // Optional: Boolean, defaults to true
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully created. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | User not authorized to perform the action. |
  | 404  | Not Found     | Household not found or other resource issues. |

### 2. Update a List
- **Description**: Updates an existing list's details, such as title or privacy settings, for the authenticated user who is the list author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "title":            null,                     // Optional: String, minimum length of 1 character if provided
    "private":          null,                     // Optional: Boolean
    "item_sort_order":  null,                     // Optional: Enum string
    "insert_new_items": null,                     // Optional: Enum string
    "description":      null,                     // Optional: String, minimum length of 1 character if provided
    "passcode":         null,                     // Optional: String, minimum length of 1 character if provided
    "categories":       null,                     // Optional: Array of strings
    "sort_ascending":   null                      // Optional: Boolean
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User not the author or not authorized. |
  | 404  | Not Found     | List not found in the user's household. |

### 3. Delete a List
- **Description**: Permanently deletes a list, restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/
  ```
- **Request Body**: No request body is needed, as the list ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully deleted. |
  | 403  | Forbidden     | User not the author or not authorized. |
  | 404  | Not Found     | List not found in the user's household. |

### 4. Search Lists
- **Description**: Searches for lists within the user's household based on provided filters, returning matching lists or a single list by ID.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":        null,                          // Optional: Positive integer, specifies a single list ID
    "title":     null,                          // Optional: String, minimum length of 1 character
    "private":   null,                          // Optional: Boolean
    "author_id": null                           // Optional: Positive integer
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Lists matching the search criteria returned. |
  | 404  | Not Found     | No lists found matching the criteria, especially if searching by ID. |

### 5. Create a List Item
- **Description**: Adds a new item to a specific list, with automatic sorting based on list settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "name":      "Milk",                        // Required: String, minimum length of 1 character
    "quantity":  null,                          // Optional: String or number, depending on implementation
    "checked":   false,                         // Optional: Boolean, indicates if item is completed
    "notes":     null,                          // Optional: String
    // Note: sort_order is handled automatically by the server based on list settings
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Item was successfully created. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User not the list author or not authorized. |
  | 404  | Not Found     | List not found in the user's household. |

### 6. Sort List Items
- **Description**: Updates the custom sort order of items in a list by providing a sequence of item IDs.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/sort/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "item_ids": [1, 2, 3]                       // Required: Array of positive integers representing item IDs in desired order
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Sort order was successfully updated. |
  | 400  | Bad Request   | Provided item IDs do not match the list's items. |
  | 403  | Forbidden     | User not the list author or not authorized. |
  | 404  | Not Found     | List not found in the user's household. |

### 7. Search List Items
- **Description**: Searches for items within a specific list based on filters, with results sorted according to list settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "id":       null,                           // Optional: Positive integer, specifies a single item ID
    "name":     null,                           // Optional: String, minimum length of 1 character
    "checked":  null,                           // Optional: Boolean
    "quantity": null                            // Optional: String or number
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Items matching the search criteria returned. |
  | 404  | Not Found     | List or item not found. |

### 8. Update a List Item
- **Description**: Modifies an existing item's details within a list, allowing partial updates.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}/
  ```
- **Request Body Example**:
  ```jsonc
  {
    "name":      null,                          // Optional: String, minimum length of 1 character if provided
    "quantity":  null,                          // Optional: String or number
    "checked":   null,                          // Optional: Boolean
    "notes":     null                           // Optional: String
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Item was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User not the list author or not authorized. |
  | 404  | Not Found     | List or item not found. |

### 9. Delete a List Item
- **Description**: Permanently removes an item from a specific list, restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}/
  ```
- **Request Body**: No request body is needed, as the list and item IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Item was successfully deleted. |
  | 403  | Forbidden     | User not the list author or not authorized. |
  | 404  | Not Found     | List or item not found. |

## Error Handling
Common errors when using the Lists API include:
- **404 Not Found**: Occurs if a list or item does not exist in the user's household. Troubleshoot by verifying the ID and ensuring the user has an active household selected.
- **403 Forbidden**: Happens when the user is not the author of the list or lacks permission. Check user authentication and confirm the user created the list.
- **400 Bad Request**: Results from invalid input, such as missing required fields or incorrect data types. Validate request bodies against the schema before sending.
- **General Network Errors**: If authentication fails, review the [Security Guide](Endpoint-Guide-[Security]) for token issues. Always handle HTTP errors gracefully in the frontend.

## Tips and Tricks
- Use the search endpoints efficiently by providing specific filters to reduce returned data and improve performance.
- When creating or updating lists, leverage optional fields like categories for better organization, but only if relevant to your use case.
- For sorting list items, ensure the item IDs are in the exact desired order to avoid unexpected results.
- Test endpoints with minimal data first to understand default behaviors, such as automatic sorting in list item creation.
- Cache list data locally if frequently accessed to minimize API calls, but refresh when updates are made.