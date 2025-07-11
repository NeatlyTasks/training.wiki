## Table of Contents
- [Recent Changes](#recent-changes)
- [Overview](#overview)
- [Endpoints](#endpoints)
  - [1. Create a List](#1-create-a-list)
  - [2. Update a List](#2-update-a-list)
  - [3. Delete a List](#3-delete-a-list)
  - [4. Search Lists](#4-search-lists)
  - [5. Create a List Item](#5-create-a-list-item)
  - [6. Update a List Item](#6-update-a-list-item)
  - [7. Delete a List Item](#7-delete-a-list-item)
  - [8. Search List Items](#8-search-list-items)
- [Error Handling](#error-handling)
- [Tips and Tricks](#tips-and-tricks)

## Recent Changes
This section summarizes key changes to the Lists API based on the last 3 commits. Changes are presented in reverse chronological order, focusing on impacts to API usage.

- **July 11, 2025**
  - Updated documentation for the create list endpoint to improve clarity and readability.

No other relevant changes were found in the last 3 commits.

## Overview
The Lists API enables users to manage lists, such as shopping lists, within a household context. It supports creating, updating, deleting, and searching lists and their items, promoting efficient organization and collaboration among household members.

For authentication details, refer to the [Security Guide](Endpoint-Guide-[Security]).

## Endpoints
This section details the available endpoints for interacting with the Lists API. Each endpoint is described with its purpose, authentication requirements, HTTP method and path, request body example (if applicable), and a table of possible HTTP responses.

### 1. Create a List
- **Description**: This endpoint allows users to create a new list associated with their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list
  ```
- **Request Body Example**: A JSON payload is required. The example below includes all possible attributes based on the schema, with comments indicating required or optional fields and constraints.
  ```jsonc
  {
    "title":            "Groceries",                  // Required: The title of the list (string, minimum length 1)
    "private":          false,                        // Optional: Whether the list is private (boolean)
    "item_sort_order":  "alphabetical",               // Optional: Sort order for items (string enum: "alphabetical", "manual", etc.), default "alphabetical"
    "insert_new_items": "top",                        // Optional: Position for inserting new items (string enum: "top", "bottom", etc.), default "top"
    "description":      "Weekly shopping needs",      // Optional: A description of the list (string, minimum length 1)
    "passcode":         "1234",                       // Optional: A passcode for the list (string, minimum length 1)
    "categories":       ["food", "household"]         // Optional: List of categories for the list (array of strings, each with minimum length 1)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | The list was successfully created. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | A related resource was not found. |

### 2. Update a List
- **Description**: This endpoint allows users to update an existing list's details, such as its title or privacy settings.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}
  ```
- **Request Body Example**: A JSON payload is required, but fields are optional for partial updates. The example includes all possible attributes.
  ```jsonc
  {
    "title":            "Updated Groceries",         // Optional: The title of the list (string, minimum length 1)
    "private":          true,                         // Optional: Whether the list is private (boolean)
    "item_sort_order":  "manual",                     // Optional: Sort order for items (string enum: "alphabetical", "manual", etc.)
    "insert_new_items": "bottom",                     // Optional: Position for inserting new items (string enum: "top", "bottom", etc.)
    "description":      "Updated weekly shopping",    // Optional: A description of the list (string, minimum length 1)
    "passcode":         "5678",                       // Optional: A passcode for the list (string, minimum length 1)
    "categories":       ["food", "essentials"]        // Optional: List of categories for the list (array of strings, each with minimum length 1)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The list was successfully updated. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list does not exist. |

### 3. Delete a List
- **Description**: This endpoint allows users to permanently delete a list from their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}
  ```
- **Request Body Example**: No request body is needed for this endpoint, as all necessary information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | The list was successfully deleted. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list does not exist. |

### 4. Search Lists
- **Description**: This endpoint allows users to search for lists within their household based on provided criteria, such as ID or title.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/search/
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional. If no filters are provided, it returns all lists in the household. The example includes all possible attributes.
  ```jsonc
  {
    "id":        123,                               // Optional: The ID of the list to search for (positive integer)
    "title":     "Groceries",                       // Optional: The title to match (string, minimum length 1)
    "private":   true,                              // Optional: Filter by privacy status (boolean)
    "author_id": 456                                 // Optional: Filter by author ID (positive integer)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The search returned one or more lists. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | No lists match the search criteria, especially if searching by ID. |

### 5. Create a List Item
- **Description**: This endpoint allows users to add a new item to a specific list within their household.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/
  ```
- **Request Body Example**: A JSON payload is required. The example is based on the schema, with comments for each attribute. Note that specific attributes may vary, but this includes all possibilities.
  ```jsonc
  {
    "name":    "Milk",                              // Required: The name of the list item (string, minimum length 1)
    "quantity": 2,                                  // Optional: The quantity of the item (integer or string, depending on context)
    "checked": false,                               // Optional: Whether the item is checked off (boolean)
    "notes":   "Low-fat variety"                    // Optional: Additional notes for the item (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 201  | Created           | The list item was successfully created. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list does not exist. |

### 6. Update a List Item
- **Description**: This endpoint allows users to update an existing item within a specific list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  PUT /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: A JSON payload is required, but fields are optional for partial updates. The example includes all possible attributes.
  ```jsonc
  {
    "name":    "Updated Milk",                      // Optional: The name of the list item (string, minimum length 1)
    "quantity": 3,                                  // Optional: The quantity of the item (integer or string)
    "checked": true,                                // Optional: Whether the item is checked off (boolean)
    "notes":   "Switch to almond milk"              // Optional: Additional notes for the item (string)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The list item was successfully updated. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list or item does not exist. |

### 7. Delete a List Item
- **Description**: This endpoint allows users to permanently delete an item from a specific list.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  DELETE /list/{list_id}/items/{item_id}
  ```
- **Request Body Example**: No request body is needed, as all necessary information is provided in the URL path.
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 204  | No Content        | The list item was successfully deleted. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list or item does not exist. |

### 8. Search List Items
- **Description**: This endpoint allows users to search for items within a specific list based on provided criteria, such as item ID or name.
- **Authentication**: Requires the user to be logged in and have a household selected.
- **HTTP Method and Path**:
  ```http
  POST /list/{list_id}/items/search
  ```
- **Request Body Example**: A JSON payload is required, but all fields are optional. If no filters are provided, it returns all items in the list. The example includes all possible attributes.
  ```jsonc
  {
    "id":      789,                                 // Optional: The ID of the item to search for (positive integer)
    "name":    "Milk",                              // Optional: The name to match (string, minimum length 1)
    "checked": true,                                // Optional: Filter by checked status (boolean)
    "quantity": 2                                   // Optional: Filter by quantity (integer or string)
  }
  ```
- **HTTP Responses**:
  | Code | Name              | Description |
  |------|-------------------|-------------|
  | 200  | OK                | The search returned one or more list items. |
  | 400  | Bad Request       | The request body contains invalid data. |
  | 403  | Forbidden         | The user is not authorized to perform this action. |
  | 404  | Not Found         | The specified list or item does not exist. |

## Error Handling
When using the Lists API, common errors may occur due to authentication issues, invalid input, or resource not found scenarios. Here are some typical errors and troubleshooting steps:

- **403 Forbidden**: This error indicates a lack of authorization, often because the user is not the author of the list or item. Ensure the user is logged in with the correct household selected and has ownership rights.
- **404 Not Found**: This occurs when a specified list or item ID does not exist or is not accessible within the user's household. Verify the ID is correct and that the resource belongs to the current household.
- **400 Bad Request**: This error is triggered by invalid input, such as missing required fields or incorrect data types. Check the request body against the schema examples and ensure all constraints (e.g., minimum string length) are met.
- **General Troubleshooting**: Always confirm authentication status first. If errors persist, review the request payload for completeness and accuracy, and ensure the household context is properly set.

## Tips and Tricks
- Use the search endpoints to efficiently filter lists and items based on specific criteria, reducing the need for multiple requests.
- For updates, leverage optional fields in the request body to make partial changes without resending all data.
- Ensure the household is selected correctly before making requests, as all operations are household-specific.
- When creating or updating lists, consider using categories and descriptions to improve organization and ease of searching.
- Test with simple requests first (e.g., creating a list) to verify authentication and connectivity before complex operations.