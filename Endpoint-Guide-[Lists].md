## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a New List](#1-create-a-new-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search for Lists](#4-search-for-lists)
  - [5. Create a New List Item](#5-create-a-new-list-item)
  - [6. Update a List Item](#6-update-a-list-item)
  - [7. Delete a List Item](#7-delete-a-list-item)
  - [8. Search for List Items](#8-search-for-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Lists API based on the last three commits that modified the relevant API and schema files. Changes are presented in reverse chronological order, focusing on user-facing impacts.

- **August 3, 2025**:
  - **Breaking Change:** Endpoint paths have been updated to include trailing slashes (e.g., `/list/{list_id}/`), requiring updates to client code that interacts with these endpoints.
  - Minor update to enum definitions in the data models; no impact on API usage or behavior.
- **July 11, 2025**:
  - Fixed docstring typos in the create list endpoint; this is a documentation change with no functional impact.
  - Another fix for docstring typos in the create list endpoint; no changes to API behavior.

## Overview
The Lists endpoint enables users to manage collections such as shopping lists or to-do lists within their household. It supports creating, updating, deleting, and searching lists and their items, facilitating organized task management. For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with lists and list items. All endpoints require proper authentication to ensure data security and context.

### 1. Create a New List
- **Description**: Creates a new list associated with the user's household. The list is linked to the authenticated user as the author.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/
  ```
- **Request Body Example**: A JSON payload is required. Below is an example with all possible attributes, including whether they are required or optional.
  ```jsonc
  {
    "title":            "Shopping List",          // Required: The title of the list (string, minimum length 1)
    "private":          false,                     // Optional: Whether the list is private (boolean, default false)
    "item_sort_order":  "ALPHABETICAL",            // Optional: Sort order for items (enum: "MANUAL", "ALPHABETICAL", "DATE_ADDED", default "ALPHABETICAL")
    "insert_new_items": "TOP",                     // Optional: Position for inserting new items (enum: "TOP", "BOTTOM", default "TOP")
    "description":      "List for groceries",      // Optional: Description of the list (string, minimum length 1)
    "passcode":         "secret",                  // Optional: Passcode for private lists (string, minimum length 1)
    "categories":       ["Food", "Drinks"]         // Optional: List of categories for items (array of strings)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The list was created successfully.       |
  | 400  | Bad Request   | Invalid input data, such as incorrect types or missing required fields. |
  | 403  | Forbidden     | The user is not authorized to perform this action. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 2. Update a List
- **Description**: Updates an existing list's details, such as title or privacy settings. Only provided fields are modified.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/
  ```
- **Request Body Example**: A JSON payload is required for updates. All fields are optional for partial updates.
  ```jsonc
  {
    "title":            "Updated Shopping List",   // Optional: The title of the list (string, minimum length 1)
    "private":          true,                      // Optional: Whether the list is private (boolean)
    "item_sort_order":  "MANUAL",                  // Optional: Sort order for items (enum: "MANUAL", "ALPHABETICAL", "DATE_ADDED")
    "insert_new_items": "BOTTOM",                  // Optional: Position for inserting new items (enum: "TOP", "BOTTOM")
    "description":      "Updated description",     // Optional: Description of the list (string, minimum length 1)
    "passcode":         "newsecret",               // Optional: Passcode for private lists (string, minimum length 1)
    "categories":       ["Food", "Household"]      // Optional: List of categories for items (array of strings)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The list was updated successfully.       |
  | 400  | Bad Request   | Invalid input data provided.             |
  | 403  | Forbidden     | The user is not the author of the list.  |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 3. Delete a List
- **Description**: Permanently deletes a specified list. Only the list's author can perform this action.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/
  ```
- **Request Body**: No request body is needed for this endpoint, as the list ID is provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The list was deleted successfully.       |
  | 403  | Forbidden     | The user is not the author of the list.  |
  | 404  | Not Found     | The specified list does not exist or is not accessible. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 4. Search for Lists
- **Description**: Searches for lists within the user's household based on provided criteria. If no criteria are given, all lists in the household are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**: A JSON payload is required. All fields are optional for flexible searching.
  ```jsonc
  {
    "id":        123,                     // Optional: The ID of a specific list to search for (positive integer)
    "title":     "Shopping",              // Optional: Filter by list title (string, minimum length 1)
    "private":   true,                    // Optional: Filter by privacy status (boolean)
    "author_id": 456                       // Optional: Filter by author ID (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The search returned matching lists.      |
  | 400  | Bad Request   | Invalid search criteria provided.        |
  | 404  | Not Found     | No lists match the search criteria, especially if searching by ID. |
  | 403  | Forbidden     | The user is not authorized to access the lists. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 5. Create a New List Item
- **Description**: Adds a new item to a specified list. Only the list's author can add items.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**: A JSON payload is required. The schema includes required and optional fields for the item.
  - Note: The actual schema for ListItemCreate is not fully detailed in the provided data, but based on context, it includes attributes like name and quantity. Assume similar structure to ListCreate for consistency.
  ```jsonc
  {
    "name":     "Milk",                   // Required: The name of the list item (string, minimum length 1)
    "quantity": 2,                        // Optional: The quantity of the item (integer or string, depending on implementation)
    "checked":  false,                    // Optional: Whether the item is checked off (boolean, default false)
    // Add other attributes based on your ListItemCreate schema if available
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 201  | Created       | The list item was created successfully.  |
  | 400  | Bad Request   | Invalid input data for the item.         |
  | 403  | Forbidden     | The user is not the author of the list.  |
  | 404  | Not Found     | The specified list does not exist.       |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 6. Update a List Item
- **Description**: Updates an existing item within a specified list. Only the list's author can modify items, and only provided fields are changed.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}/
  ```
- **Request Body Example**: A JSON payload is required for updates. All fields are optional.
  ```jsonc
  {
    "name":     "Updated Milk",           // Optional: The name of the list item (string, minimum length 1)
    "quantity": 3,                        // Optional: The quantity of the item (integer or string)
    "checked":  true,                     // Optional: Whether the item is checked off (boolean)
    // Add other attributes based on your ListItemUpdate schema if available
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The list item was updated successfully.  |
  | 400  | Bad Request   | Invalid input data provided.             |
  | 403  | Forbidden     | The user is not the author of the list.  |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 7. Delete a List Item
- **Description**: Permanently deletes a specified item from a list. Only the list's author can delete items.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}/
  ```
- **Request Body**: No request body is needed, as the list and item IDs are provided in the URL path.
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 204  | No Content    | The list item was deleted successfully.  |
  | 403  | Forbidden     | The user is not the author of the list.  |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

### 8. Search for List Items
- **Description**: Searches for items within a specified list based on provided criteria. If no criteria are given, all items in the list are returned.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search/
  ```
- **Request Body Example**: A JSON payload is required. All fields are optional for flexible searching.
  ```jsonc
  {
    "id":      789,                       // Optional: The ID of a specific item to search for (positive integer)
    "name":    "Milk",                    // Optional: Filter by item name (string, minimum length 1)
    "checked": true,                      // Optional: Filter by checked status (boolean)
    // Add other attributes based on your ListItemSearch schema if available
  }
  ```
- **HTTP Responses**:
  | Code | Name          | Description                              |
  |------|---------------|------------------------------------------|
  | 200  | OK            | The search returned matching list items. |
  | 400  | Bad Request   | Invalid search criteria provided.        |
  | 404  | Not Found     | The specified list or item does not exist. |
  | 403  | Forbidden     | The user is not authorized to access the list. |
  | 500  | Internal Server Error | An unexpected server error occurred.     |

## Error Handling
- **404 Not Found**: Occurs when a specified list or item ID does not exist or is not accessible within the user's household. Check that the ID is correct and the user has access.
- **403 Forbidden**: Happens when the user is not the author of the list and attempts to modify or delete it. Ensure the authenticated user is the list creator.
- **400 Bad Request**: Triggered by invalid input, such as incorrect data types or missing required fields. Validate request data against the schema before sending.
- **500 Internal Server Error**: Indicates an unexpected server-side issue. Retry the request or contact support if persistent.
- Common troubleshooting: Always include a household in authentication; verify JSON payloads for syntax errors or constraint violations specific to lists, such as ensuring categories are arrays of strings.

## Tips and Tricks
- Use the search endpoints for efficient filtering of lists and items, reducing the need for multiple API calls.
- When creating or updating lists, leverage optional fields like categories to organize items effectively.
- Handle partial updates carefully by only including changed fields in the request body to avoid overwriting unintended data.
- Test authentication thoroughly, as all endpoints require a selected household; ensure the security token includes household context.
- For large datasets, use search criteria to paginate or filter results, improving performance and user experience.