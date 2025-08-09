## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search for Lists](#4-search-for-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Update List Item Sort Order](#6-update-list-item-sort-order)
  - [7. Search for List Items](#7-search-for-list-items)
  - [8. Update a List Item](#8-update-a-list-item)
  - [9. Delete a List Item](#9-delete-a-list-item)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes the key changes to the Lists API based on the most recent commits. Changes are listed in reverse chronological order, focusing on aspects that affect API usage.

- **August 08, 2025**:
  - Added a new endpoint for updating the sort order of list items.
  - Added a new endpoint for searching list items within a specific list.
  - Updated the search lists endpoint to refine how household restrictions are applied, potentially improving search efficiency.
- **August 03, 2025**:
  - **Breaking Change:** Updated endpoint paths to include trailing slashes (e.g., `/list/{list_id}/` instead of `/list/{list_id}`). Clients must update their requests to avoid 404 errors.
  - **Breaking Change:** Similar path changes for list item endpoints (e.g., `/list/{list_id}/items/{item_id}/`). This requires adjustments in API calls to maintain compatibility.
- **July 11, 2025**:
  - Minor documentation updates in the create list endpoint; no changes to functionality or schema.

## Overview
The Lists API enables users to manage customizable lists and their associated items, facilitating organization of tasks, shopping, or other grouped data within a household context. This feature supports creating, updating, deleting, and searching lists and items, with options for sorting and filtering to enhance usability and efficiency.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Lists API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a List
- **Description**: Creates a new list associated with the user's household. The list includes details like title and optional attributes such as privacy settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example** (JSON required for creating a list):
  ```jsonc
  {
    "title":     "Grocery List",          // Required: String, minimum length of 1 character
    "private":   false,                   // Optional: Boolean, defaults to false if not provided
    "description": "Weekly shopping items",// Optional: String, minimum length of 1 character if provided
    "passcode":  null,                    // Optional: String, minimum length of 1 character if provided; used for private access
    "categories": ["Produce", "Dairy"]    // Optional: Array of strings, each with minimum length of 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | List was successfully created. |
  | 400  | Bad Request   | Invalid input data provided. |
  | 403  | Forbidden     | User is not authorized to perform the action. |
  | 404  | Not Found     | Household not found or other resource issues. |

### 2. Update a List
- **Description**: Updates an existing list's details, such as title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example** (JSON optional for partial updates; can be empty):
  ```jsonc
  {
    "title":       "Updated Grocery List", // Optional: String, minimum length of 1 character if provided
    "private":     true,                   // Optional: Boolean
    "description": null,                   // Optional: String, minimum length of 1 character if provided; set to null to remove
    "passcode":    "secret",               // Optional: String, minimum length of 1 character if provided
    "categories":  ["Produce"]             // Optional: Array of strings, each with minimum length of 1 character
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | List was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User is not the author of the list. |
  | 404  | Not Found     | List does not exist or not accessible. |

### 3. Delete a List
- **Description**: Permanently deletes a specified list. This action is restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body**: No JSON body is needed, as the list ID is provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | List was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the list. |
  | 404  | Not Found     | List does not exist or not accessible. |

### 4. Search for Lists
- **Description**: Searches for lists within the user's household based on provided criteria. Returns all matching lists or a single list if an ID is specified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search
  ```
- **Request Body Example** (JSON optional; if no body, returns all lists in household):
  ```jsonc
  {
    "id":       123,                       // Optional: Integer, positive; specifies a single list by ID
    "title":    "Grocery",                 // Optional: String, minimum length of 1 character; filters by title
    "private":  false,                     // Optional: Boolean; filters by privacy status
    "author_id": 456                       // Optional: Integer, positive; filters by author ID
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Lists matching the search criteria returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | No lists found matching the criteria. |

### 5. Create a List Item
- **Description**: Adds a new item to a specified list. Restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items
  ```
- **Request Body Example** (JSON required for creating an item):
  ```jsonc
  {
    "name":      "Apples",                 // Required: String, minimum length of 1 character
    "quantity":  5,                        // Optional: Integer or string, represents item count or description
    "checked":   false,                    // Optional: Boolean, indicates if item is completed
    "notes":     "Organic variety"         // Optional: String, additional details about the item
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 201  | Created       | Item was successfully created. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User is not authorized to add items. |
  | 404  | Not Found     | List does not exist or not accessible. |

### 6. Update List Item Sort Order
- **Description**: Sets a custom sort order for all items in a specified list based on the provided item ID sequence.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/sort
  ```
- **Request Body Example** (JSON required to specify sort order):
  ```jsonc
  {
    "item_ids": [101, 102, 103]            // Required: Array of integers, represents the desired order of item IDs
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Sort order was successfully updated. |
  | 400  | Bad Request   | Provided item IDs do not match the list's items. |
  | 403  | Forbidden     | User is not authorized to update the list. |
  | 404  | Not Found     | List does not exist or not accessible. |

### 7. Search for List Items
- **Description**: Searches for items within a specific list based on provided criteria. Returns matching items, sorted by sort order if defined.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example** (JSON optional; if no body, returns all items in list):
  ```jsonc
  {
    "id":      101,                        // Optional: Integer, positive; specifies a single item by ID
    "name":    "Apples",                   // Optional: String, minimum length of 1 character; filters by name
    "checked": true                        // Optional: Boolean; filters by completion status
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Items matching the search criteria returned. |
  | 400  | Bad Request   | Invalid search criteria provided. |
  | 404  | Not Found     | List or item does not exist or not accessible. |

### 8. Update a List Item
- **Description**: Updates an existing item's details in a specified list. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example** (JSON optional for partial updates; can be empty):
  ```jsonc
  {
    "name":     "Updated Apples",          // Optional: String, minimum length of 1 character if provided
    "quantity": 10,                        // Optional: Integer or string
    "checked":  true,                      // Optional: Boolean
    "notes":    null                       // Optional: String; set to null to remove
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 200  | OK            | Item was successfully updated. |
  | 400  | Bad Request   | Invalid input data. |
  | 403  | Forbidden     | User is not authorized to update the item. |
  | 404  | Not Found     | List or item does not exist or not accessible. |

### 9. Delete a List Item
- **Description**: Permanently deletes a specified item from a list. Restricted to the list's author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body**: No JSON body is needed, as the list and item IDs are provided in the path.
- **HTTP Responses**:
  | Code | Name          | Description |
  |------|---------------|-------------|
  | 204  | No Content    | Item was successfully deleted. |
  | 403  | Forbidden     | User is not authorized to delete the item. |
  | 404  | Not Found     | List or item does not exist or not accessible. |

## Error Handling
Common errors when using the Lists API include authentication issues, invalid input, and resource not found scenarios. Here are troubleshooting steps tailored to lists:

- **403 Forbidden**: Ensure the user is logged in, has a household selected, and is the author of the list or item. Check authentication tokens and household context.
- **404 Not Found**: Verify that the list or item ID exists and belongs to the user's household. Use the search endpoints to confirm IDs before operations.
- **400 Bad Request**: Validate input data against schema requirements, such as string lengths or array formats. For search endpoints, ensure filters are correctly formatted.
- **General Network Errors**: If requests fail due to timeouts or connectivity, confirm API endpoint paths (including trailing slashes) and retry after checking network status.

## Tips and Tricks
- Use the search endpoints to efficiently query lists and items without fetching all data, reducing unnecessary API calls.
- When updating resources, provide only the fields that need to change to minimize data transfer and avoid overwriting unintended values.
- Leverage optional parameters like categories or sort orders during list creation to customize behavior for specific use cases.
- For bulk operations, such as sorting items, ensure the item IDs are accurate and complete to avoid bad request errors.
- Test endpoints with minimal data first to understand default behaviors, then add optional fields as needed.